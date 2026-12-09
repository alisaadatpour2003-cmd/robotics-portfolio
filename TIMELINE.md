# Development timeline

| Period | Technical milestone | Evidence |
| --- | --- | --- |
| July–November 2024 | Brought up ROS 2 and CAN on Raspberry Pi for Test Setup, documented a two-way IMU CAN test, and investigated HEXA operator startup. | Bench notes and August 2024 IMU bring-up guide. |
| October 2024 | Iterated the ESP32 IMU firmware and battery handling. | Four original commits recovered from the IMU source archive. See the commit IDs and recorded author in the IMU repository. |
| February–December 2025 | Established CAN-to-MATLAB communication, integrated FUM actuator feedback, and ran a mechanically coupled Maxon–SMC test. Contributed HEXA/NEXA integration documentation. | Test Setup and HEXA milestones. Seven original 2025 NEXA ROS commits survive in the curated lineage with their dates and messages. |
| March–October 2026 | Iterated Test Setup Simulink models from impedance control to selectable drive modes and timing analysis. | Historical snapshots are on archive branches and tags. |
| August–November 2026 | Developed STM32H743/FreeRTOS servo trajectory execution and telemetry for EPP. Produced the standalone Simulink CAN decoder for NEXA. | EPP commissioning clip and original November baseline. The EPP README also records three August commits from the separate STM32F1 prototype. |
| December 2026 | Verified a hardware EPOS4 statusword read through MATLAB/ADS, TwinCAT and PEAK PCAN. Confirmed the Test Setup final v3 handoff. | Test Setup TwinCAT validation note and the `bench-v3-final` Git tag. |

Milestone dates come from test records, archive metadata or original Git history. Portfolio documentation and source imports carry their actual commit dates.
