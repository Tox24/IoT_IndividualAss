# IoT Individual Assignment

## Abstract

Documentation of the individual assignment for the *"IoT Algorithms and Services"* course at *Sapienza Università di Roma*.

It covers the requested requirements and the parts completed so far.

## Repository Structure

- `iot_individual_ass_pio/` — Main PlatformIO / ESP-IDF project (`heltec_wifi_lora_32_V3`).
- `iot_individual_ass/` — Earlier ESP-IDF project version (with an auxiliary UART library).
- `energy_evaluation/` — PlatformIO / Arduino sketch (`esp32s3_cam_n16r8`) for INA219 current and voltage measurements.
- `Generator/` — Python script (`generator.py`) that generates the sinusoidal test signal.
- `assets/` — Screenshots and hardware setup photo referenced in this document.

## Assumptions

All measurements were performed using a 50 Hz sinusoidal input signal.

## Assignment

### Maximum Sampling Frequency

#### Clock and `vTaskDelay`

The ESP32-S3 FreeRTOS tick rate is configured to 100 Hz (`CONFIG_FREERTOS_HZ=100`), which corresponds to a 10 ms tick period. When `vTaskDelay()` is used to control sampling intervals, it is therefore impossible to sample faster than:

$$\frac{1}{0.01\,\text{s}} = 100\,\text{Hz}$$

The tick period can be lowered to 1 ms (1000 Hz), but that increases power consumption, and the other approaches tested proved better. Calling `vTaskDelay(pdMS_TO_TICKS(1))` at a 10 ms tick rate rounds down to `0` ticks, so the task cannot block for 1 ms and ends up triggering the watchdog.

#### Faster Sampling Without DMA

Replacing `vTaskDelay()` with `esp_rom_delay_us(delay_us)` allows delays on the order of microseconds, raising the theoretical upper bound to:

$$\frac{1}{10^{-6}\,\text{s}} = 1\,000\,000\,\text{Hz}$$

In practice, this limit is constrained by the ADC conversion time: a single `adc_oneshot_read()` call takes approximately 54 µs. Including a 1 µs delay, the theoretical maximum frequency becomes:

$$\frac{1}{10^{-6}\,\text{s} + 54 \times 10^{-6}\,\text{s}} \approx 18\,181.82\,\text{Hz}$$

Without the extra delay, `vFastSampler` measured 18,470 samples in 1,000,005 µs (18,469.91 Hz, averaging 54 µs per read):

![adc_oneshot_read test](assets/test_adc_oneshot.png)

### Optimal Frequency

The **FFT** is computed in a dedicated *FFT Task* (`vFFTTask`) on the samples collected by the *Sampler Task* (`vAdaptiveAnalogSamplerTask`).

In `DEMO` mode, the *FFT Task* is created at startup and waits for a notification from the *Sampler Task*. Right after each sampling window completes, it runs the FFT to find the dominant frequency (maximum power) and the highest frequency component above threshold (`highest_freq`).

The sampling frequency is then updated as:

$$\text{adaptive\_sampling\_freq} = \text{highest\_freq} \times 5.0$$

clamped between `MIN_SAMPLE_RATE` (50 Hz) and `MAX_SAMPLE_RATE` (20,000 Hz), to avoid aliasing and preserve good signal reconstruction.

![FFT Task screenshot](assets/FFT_task_screen.png)

*Note: screenshot taken from an earlier revision before aggregation was moved into a dedicated task.*

### Window Aggregation

Collected samples are passed to both the *FFT Task* (via task notification) and the *Aggregator Task* (`vAggregatorTask`, via queue).

The *Aggregator Task* computes the average over a window of `NUM_SAMPLES = 1024` samples and forwards the result to the *MQTT Task* (`vMQTTPublishTask`), which publishes it to **AWS IoT Core** over Wi-Fi (MQTT over TLS, port 8883, topic `esp32/data`).

### MQTT Payload

Each transmitted `aggregated_data_t` record contains:

1. `average`: average sample value over the window.
2. `execution_time`: total time taken to sample the window, in microseconds (µs).
3. `sampled_freq`: effective sampling frequency of the window, in Hz.
4. `sample_number`: number of samples in the window (`1024`).

## Evaluations

### Per-Window Execution Time

Per-window execution time is measured during sampling using `esp_timer_get_time()` (in microseconds). In the AWS IoT Core capture below, a 1,024-sample window sampled at 245.64 Hz took approximately 4.17 s.

### Data Volume

Aggregating data and using adaptive sampling significantly reduce the transmitted data volume.

![Aggregated data struct](assets/agg_data_struct.png)

The aggregated fields are grouped in `aggregated_data_t` and published at nearly constant intervals. Between consecutive windows the sampler pauses for 10 ms (`vTaskDelay(pdMS_TO_TICKS(10))`), so almost all of the cycle time is spent sampling.

#### Example

For a 50 Hz signal sampled at 250 Hz with `NUM_SAMPLES = 1024`:

$$\text{sampling\_time} = \frac{1}{250\,\text{Hz}} \times 1024 = 4.096\,\text{s}$$

With a raw struct size of 16 bytes (`3 × float` + `1 × int` = 128 bit):

$$\text{bit\_rate}_{\text{agg}} = \frac{128\,\text{bit}}{4.096\,\text{s}} \approx 31.25\,\text{bit/s}$$

Sending every individual 32-bit sample instead would require:

$$\text{bit\_rate}_{\text{raw}} = 32\,\text{bit} \times 250\,\text{s}^{-1} = 8\,000\,\text{bit/s}$$

So aggregating the struct sends roughly **0.4%** of the raw data volume (note: over MQTT the struct is serialized as JSON, so the actual wire payload is larger than the raw 16-byte struct).

![MQTT data on AWS IoT Core](assets/MQTT_screen.png)

### Energy Consumption

Current consumption was measured with an INA219 sensor (`energy_evaluation/`).

Fast sampling (~18 kHz) drew an average current of **43.34 mA** (at 4.22 V bus voltage):

![Fast sampler energy consumption](assets/energy_cons_fast.png)

Adaptive sampling drew an average current of **38.87 mA** (at 4.88 V bus voltage):

![Adaptive sampler energy consumption](assets/adaptive_cons.png)

Comparing the average current:

$$\frac{38.87\,\text{mA}}{43.34\,\text{mA}} \approx 0.8969$$

The adaptive sampler therefore draws about **10% less average current** than the fast sampler.

I was not able to measure the energy consumption of the full firmware (including Wi-Fi and MQTT) because the INA219 was not properly soldered, causing the ESP32-S3 to repeatedly reboot under Wi-Fi current spikes:

![ESP32-S3 rebooting under Wi-Fi spikes](assets/restarting_esp.png)

## Hardware Setup

![Hardware setup](assets/struct.jpg)

*Test bench with the Heltec WiFi LoRa 32 V3 (ESP32-S3) on the breadboard, the ESP32-S3 CAM board, and the INA219 current/voltage sensor.*

## Bonuses

### Different Signals

Signals with different frequencies should not affect the adaptive sampling behavior. As long as the signal is initially oversampled, the FFT identifies the highest frequency component and adjusts the sampling frequency accordingly.
