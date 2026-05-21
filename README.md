# Smart Irrigation System with ESP32 and Blynk

An automated, hardware-enforced smart irrigation system engineered using the ESP32 Devkit V2. This system optimizes water consumption by combining soil hydration analysis with automated water tank level evaluations, preventing pump damage and ensuring precise agricultural management.

---

## System Architecture & Logic

The system operates on an automated feedback loop governed by dual-sensor thresholds, preventing dry-running of the submersible pump through strict hardware isolation.

1. **Soil Moisture Analysis:** Continuously samples soil hydration levels. If moisture falls below the optimal threshold (indicating dryness), an irrigation cycle is considered.
2. **Water Tank Level Verification:** Before activating the pump, an ultrasonic sensor measures the available water depth to enforce safety limits:
   - **Safe (>= 30%):** Irrigation is authorized to proceed.
   - **Low (< 30%):** Issues a telemetry warning; automation is bypassed to conserve resources.
   - **Critical (< 10%):** Complete automation shutdown, local buzzer alarm activation, and critical error logging.
3. **Hardware Isolation Control:** Employs a 10A 220V DC relay to physically isolate the high-current pump power circuit from the low-power ESP32 microcontroller logic, executing fixed-duration (1000ms) watering pulses.
4. **Manual Override:** Integrates a secure manual control pipeline via the Blynk interface, resetting automatically post-execution to maintain predictable states.

---

## Hardware Components

- **Microcontroller:** ESP32 Devkit V2 (Wi-Fi enabled for cloud platform integration)
- **Primary Sensors:** - LM393 Soil Moisture Sensor (Analog hydration mapping)
  - HC-SR04 Ultrasonic Sensor (Proximity-based water level depth measurement)
- **Actuators & Indicators:**
  - 10A 220V DC Relay Module
  - 5V Submersible Water Pump
  - Local Hardware Buzzer (Fault and critical alert signaling)
- **Enclosure & Power Distribution:**
  - Parallel DC Barrel Jack (Dedicated 5V pump power supply)
  - Mini USB Interface (Dedicated ESP32 logic power supply)
  - Water-resistant wiring and protective plastic enclosure box for environmental isolation

---

## Cloud Integration & Telemetry

The infrastructure leverages the Blynk IoT framework for real-time data visualization, operational logging, and remote management:
- **Gauges & Visualization:** Provides instant telemetry parsing raw sensor inputs into readable percentage metrics for both soil moisture and tank depth.
- **Time-Lapse Analytics:** Features historical trend graphs tracking resource utilization over configurable windows (6 hours, 1 day, 1 week, and 1 month) to monitor seasonal consumption.
- **Asynchronous Alerts:** Forwards structural events including sensor failures, low-water warnings, and hardware shutdowns directly to the operator interface.

---

## Software Infrastructure (Code Highlights)

### 1. Reliable Proximity Measurement
To eliminate physical noise, echo bouncing, and false readings, the system utilizes a multi-sample averaging filter before updating states:

```cpp
long getReliableWaterLevel(int samples = 3) {
    long total = 0, validSamples = 0;
    for (int i = 0; i < samples; i++) {
        long reading = getWaterLevel();
        if (reading > 0) { 
            total += reading; 
            validSamples++; 
        }
        delay(50);
    }
    return (validSamples == 0) ? -1 : total / validSamples;
}
