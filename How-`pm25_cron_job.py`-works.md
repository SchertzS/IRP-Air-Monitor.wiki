Welcome to the IRP-Air-Monitor wiki!

# Execution flow
First the sensor(s) connections are initialized. Moving into MAIN the sensors wake up with `wake_sensor()`. A 5 second delay will occur, along with subsequent delays that are in place to reduce timing/power/noise, or reading too fast errors. Once 'warmed up' the sensors are attempting to read data: `read_sensor()`. Sensor(s) are 'put to sleep' after data has been read . 'Put to sleep' is more like a psuedo-sleep because the system is not going into true deep sleep like a microcontroller. The pins connecting the sensor(s) to the Raspberry Pi are shutoff. The read data is then logged and appended to the buffer. This process will repeat until the set buffer threshold is met before saving the data (`write_to_csv()`) to a persistant .csv (eventually to a database).
```

                                                                                                      if buffer !full
serial connect ---> wake_sensor() ---> read_sensor() ---> sleep_sensor() ---> load_buffer() ------------------------------->------->  save_buffer() 
                                                                                               |                          |
                                                                                if buffer full |                          |  
                                                                                               -------> write_to_csv()----^ 
```


# Initial Configuration


* **`BUFFER_PATH` (`pm25_buffer.json`)**

  * At startup, `load_buffer()` checks `if os.path.exists(BUFFER_PATH)`.
  * If the file doesn’t exist, it just returns an empty list `[]`.
  * Later, when calling `save_buffer(buffer)`, Python opens the file in `"w"` mode and writes the JSON.
  * So the JSON buffer file will **automatically get created** once you save the first reading.

* **`CSV_PATH` (`air_quality_log.csv`)**

  * In `write_to_csv()`, by opening the CSV with `"a"` (append) mode.
  Python, `"a"` will **create the file if it doesn’t exist**.
  * That means the CSV will also be automatically created the first time you hit the `WRITE_THRESHOLD` and try to append readings.

* **Other files (`LED_PATH`)**

  * That one (`/sys/class/leds/ACT/brightness`) is a **system-provided file** by Raspberry Pi OS, not something the script creates. 
  It already exists in `/sys` and the script just writes `1` or `0` to control the LED.

So to summarize:

`pm25_buffer.json` → created automatically the first time you save a reading to buffer.
`air_quality_log.csv` → created automatically the first time the threshold is reached.
`LED_PATH` → already exists in the OS, not created by your code.


---


# Purpose of the Buffer

1. **Reduce Writes to the SD Card**

   * Writing data frequently (every few seconds or minutes) directly to the SD card wears it out faster.
   * Instead, your script collects multiple readings in **RAM** (the buffer) and only writes them to the CSV after reaching a threshold (e.g., 6 readings).
   * This dramatically extends SD card life.

2. **Handle Intermittent Failures (see section [2 Layer Durability](#2-layer-durability) for details)**

   * Sometimes a sensor read fails (e.g., “no start of frame” errors).
   * The buffer allows you to retry and still keep partial data in memory before committing to storage.

3. **Batch Writes = Efficiency**

   * Writing in chunks is more efficient than many small writes.
   * It reduces file fragmentation and ensures cleaner log files.

---

## How It’s Used

In your script:

1. **Loading the Buffer**

   ```python
   buffer = load_buffer()
   ```

   * Reads any existing JSON file (`pm25_buffer.json`) to restore unsaved readings.
   * This means if the Pi reboots unexpectedly, the last few unsaved readings are not lost.

2. **Appending New Data**

   ```python
   buffer.append(reading)
   ```

   * Each successful sensor reading gets added to the buffer list in memory.

3. **Threshold Check**

   ```python
   if len(buffer) >= WRITE_THRESHOLD:
       write_to_csv(buffer)
       buffer = []
   ```

   * Once the buffer reaches your threshold (e.g., 6), all readings are **flushed to the CSV file**.
   * Then the buffer is cleared and starts fresh.

4. **Saving Between Runs**

   ```python
   save_buffer(buffer)
   ```

   * The buffer (JSON) is updated even if it hasn’t hit the threshold yet.
   * This ensures data isn’t lost if power cuts before the next CSV write.

---

## Example

Imagine your cron job runs every 5 minutes:

* At **12:00** → reading 1 saved to buffer.
* At **12:05** → reading 2 saved to buffer.
* … continues until 6 readings total.
* At **12:30** → buffer length = 6 → all readings written to `air_quality_log.csv`, buffer cleared.

If the Pi lost power at **12:25**, readings 1–5 would still survive inside `pm25_buffer.json` and be recovered on next boot.

---

**In short:**
The buffer acts as a **temporary staging area in RAM + JSON file** to protect against power loss, reduce SD wear, and make writing more efficient. It’s like a clipboard that only pastes to the permanent log once it has enough data.

---

# 2 Layer Durability
1. an in-memory Python list called `buffer`, and
2. a **disk-persisted** JSON file at `BUFFER_PATH`.

That combo is what gives protection against power loss.

Here’s how it actually plays out in your script, step by step:

1. **Read → prove it happened (LED 1):**
   `read_sensor()` succeeds → you blink once and return a row like
   `[timestamp, pm10, pm25, pm100]`.

2. **Recover prior unsent readings from disk:**
   `buffer = load_buffer()` loads any rows that were previously staged in `pm25_buffer.json`.

   * If the last run died mid-way, those rows are still there because they were written to disk on the previous run.

3. **Stage the new reading to RAM and disk (LED 2):**

   * `buffer.append(reading)` puts the new row in RAM.
   * `save_buffer(buffer)` immediately writes the whole list to `pm25_buffer.json`.
     This is the **key protection**: even if power dies **before** you ever reach the CSV threshold, your rows are already persisted in the JSON file and will be picked up next time by `load_buffer()`.

4. **Batch commit to CSV when threshold is hit (LED 3):**

   * When `len(buffer) >= WRITE_THRESHOLD`, you call `write_to_csv(buffer)` and then set `buffer = []`.
   * After clearing, you call `save_buffer(buffer)` again so the on-disk JSON matches the now-empty in-memory buffer.

5. **Flush to storage:**

   * `write_to_csv` ends with `os.sync()`, which asks the OS to flush dirty pages to disk (good!).
   * (More on making this even safer below.)

### What failures this design already handles

* **Power loss before threshold** (e.g., after 2/6 readings):
  Readings are safe in `pm25_buffer.json`. On the next run, `load_buffer()` resurrects them, and you keep accumulating until you eventually hit `WRITE_THRESHOLD` and write the whole batch to CSV.
* **Corrupted JSON** (unclean shutdown while writing JSON):
  You catch `json.JSONDecodeError` in `load_buffer()` and fall back to `[]`, so the script keeps running rather than crashing. (You will lose the unreadable buffer though.)

### The one risky edge case (duplicates)

There’s a tiny window where duplicates could happen:

* You **write to CSV** (success), then set `buffer = []`, **but power dies before** the subsequent `save_buffer(buffer)`.
* On the next run, `load_buffer()` still sees the **old** JSON with the readings that were already written to CSV and will attempt to write them again once the threshold hits → **possible duplicates**.

This is rare but real. The fix is to make the buffer “transactional.”
