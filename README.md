# Ali Saadatpour | Robotics Portfolio

Real-time motion control, embedded firmware, CAN/CANopen and hardware-in-the-loop test systems. My primary project is a three-actuator knee-joint test bench at FUM CARE, Ferdowsi University of Mashhad.

## Featured projects

| Project | What to look at | Repository |
| --- | --- | --- |
| Test Setup | Maxon EPOS4, FUM and SMC drive integration, Simulink/Stateflow, calibration and timing. The final model is tagged `bench-v3-final`. | `test-setup` |
| EPP Steering Test Bench | Delta ASDA-A2 trajectory execution with STM32H743, FreeRTOS and CANopen. Includes host telemetry, an offline HMI and a commissioning video. | `epp-steering-test-bench` |
| NEXA Knee Exoskeleton | ROS 2 and SocketCAN integration, Simulink feedback decoding and STM32 foot-pressure firmware. | `nexa-knee-exoskeleton` |
| HEXA Hip Exoskeleton | Raspberry Pi integration, ROS 2 and SocketCAN control, session logging and a synthetic gait analysis example. | `hexa-hip-exoskeleton` |
| LINK2R Robot Control | Nonlinear two-link dynamics, discrete LQI and Gaussian-process tuning in MATLAB, with C++/CUDA logging experiments. | `link2r-control` |
| Multisensor CAN Data Logger | Time-stamped EMG, IMU, insole-pressure and load-cell capture over SocketCAN. Includes synthetic frame verification. | `multisensor-can-data-logger` |
| ICM-20948 IMU Nodes | ESP32/ESP-NOW and STM32G431/CAN firmware, with documented ESP32–Raspberry Pi CAN bring-up. | `imu-sensor-nodes` |

## Additional projects

| Area | Project | Repository |
| --- | --- | --- |
| Drive integration | MATLAB/Simulink C++ S-functions for FUM APPL torque and EPOS4 velocity | `simulink-drive-sfunction-prototypes` |
| Motor commissioning | Read-only CAN trace analysis for a physiotherapy servo | `physio-servo-diagnostics` |
| Embedded protocol | STM32 USB CDC and Win32 prototypes for the APPL packet format | `appl-serial-protocol` |
| Network integration | TCP/IP to SocketCAN bridge, framing variants and Simulink message packing | `tcp-ip-can-bridge` |
| Real-time measurement | Periodic-loop and scheduler timing experiments in Visual C++ | `windows-realtime-jitter` |
| Simulation | Single-axis quadcopter altitude tracking in MATLAB/Simulink | `drone-altitude-control` |
| Estimation | Kalman filtering study and synthetic position and velocity estimator | `kalman-filter-notes` |
| Numerical methods | MATLAB steady heat-conduction solver with an analytical comparison | `steady-heat-conduction` |

See the [development timeline](TIMELINE.md) for milestones and preserved Git evidence.
