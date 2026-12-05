# SATY Pump Firmware (STM32F407) – with SEN66 Module

Firmware for a pump controller on STM32F407VET6, running FreeRTOS. Developed by
[team / company name]. This repository is published as a reference for organizing
files in embedded firmware that uses FreeRTOS, RTC, FatFS and SIM7600 connectivity.

## My Contributions
I added the SEN66 module to the base firmware and was responsible for:

- **SEN66 driver** (`Core/App/Libraries/Sen66/Sen66.c`): I2C communication, starting
  continuous measurement, reading 27 bytes, per-word CRC-8 validation, and conversion
  to physical units.
- **Application layer** (`Core/App/sen66_app.c`): OK / WARMING_UP / ERROR status,
  normalization of error data, and an API for the reading task.
- **Sensor task** (`TaskDocCamBien` in `ChuongTrinhChinh.cpp`): initializes the SEN66,
  reads it periodically, and updates shared data.
- **SEN66 part of the data-sending task** (`TaskPostDataMQTT`): packs the SEN66
  fields into telemetry sent to ThingsBoard.
- **Time from the DS3231 RTC**, included as the `ThoiGian` field in telemetry.

## Not My Work
The base firmware was developed by the team / company, including: pump and relay
control on a schedule, the SIM7600 library (`Sim7600x.c`) and shared AT commands,
RS232 fuel measurement, GNSS, PZEM004T, SD card / FatFS, and the project structure.

## Architecture
SEN66 –I2C1→ STM32 (TaskDocCamBien) → application layer → TaskPostDataMQTT → SIM7600
(AT+CMQTT) → ThingsBoard

## Verified Results
- The device sends 9 measurement fields and `ThoiGian` to ThingsBoard over MQTT.
- Screenshot recorded on 09/04/2026: PM1.0 17.5; PM2.5 21.0; PM10 24.5 µg/m³;
  temperature 26.83 °C; humidity 51.6 %RH; CO2 975 ppm.

## Build Configuration
1. Copy `Core/App/token.example.h` to `Core/App/token.h`.
2. Fill in `THINGSBOARD_HOST`, `THINGSBOARD_TOKEN`, `API_KEY`, and `API_DEVICE_ID`.
3. Replace `****` in `Core/App/Libraries/Posrget/Postget.h` and `05_RTC.cpp` with your server host.
4. Do not commit `token.h`. It is already listed in `.gitignore`.

## Build and Flash
Open the project in STM32CubeIDE, build it, and flash it to an STM32F407VET6 board.

## License
[Per team / company policy. If unclear, use: "No license to reuse granted; for reference only."]
