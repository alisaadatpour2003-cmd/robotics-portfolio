# Ali Saadatpour | Robotics Portfolio

Real-time motion control, embedded firmware, CAN/CANopen and hardware-in-the-loop test systems. My primary project is a three-actuator knee-joint test bench at FUM CARE, Ferdowsi University of Mashhad.

## Featured projects

| Project | What to look at | Repository |
| --- | --- | --- |
| Simulink · Knee test bench | Stateflow sequences Maxon position, FUM load and SMC assistance on a three-drive bench. The final model is tagged `bench-v3-final`. | [SetupMotor](https://github.com/alisaadatpour2003-cmd/SetupMotor/tree/main/simulink) |
| ROS 2 · Knee motion replay | The same knee-motion algorithm on the same bench. A 100 Hz publisher sends the three references together. C++ nodes handle the drives and Python logs feedback. | [ROS 2 source](https://github.com/alisaadatpour2003-cmd/SetupMotor/tree/ros2/knee-trajectory-100hz/ros2-bench) |
| HEXA Hip Exoskeleton | Raspberry Pi integration, ROS 2 and SocketCAN control, session logging and a synthetic gait analysis example. | [hexa-hip-exoskeleton](https://github.com/alisaadatpour2003-cmd/hexa-hip-exoskeleton) |
| NEXA Knee Exoskeleton | ROS 2 and SocketCAN integration, Simulink feedback decoding and STM32 foot-pressure firmware. | [nexa-knee-exoskeleton](https://github.com/alisaadatpour2003-cmd/nexa-knee-exoskeleton) |
| ICM-20948 IMU Nodes | ESP32/ESP-NOW and STM32G431/CAN firmware, with documented ESP32–Raspberry Pi CAN bring-up. | [imu-sensor-nodes](https://github.com/alisaadatpour2003-cmd/imu-sensor-nodes) |
| Real-time motion control | STM32H743 and FreeRTOS schedule CANopen setpoints at 1 kHz for a Delta ASDA-A2. Separate experiments cover TwinCAT communication and Windows loop timing. | [EPP](https://github.com/alisaadatpour2003-cmd/epp-steering-test-bench) · [TwinCAT](https://github.com/alisaadatpour2003-cmd/SetupMotor/blob/main/docs/twincat-can-validation.md) · [Jitter](https://github.com/alisaadatpour2003-cmd/windows-realtime-jitter) |

## Additional projects

| Area | Project | Repository |
| --- | --- | --- |
| LINK2R Robot Control | Nonlinear two-link dynamics, discrete LQI and Gaussian-process tuning in MATLAB, with C++/CUDA logging experiments. | [link2r-control](https://github.com/alisaadatpour2003-cmd/link2r-control) |
| Multisensor CAN Data Logger | Time-stamped EMG, IMU, insole-pressure and load-cell capture over SocketCAN. Includes synthetic frame verification. | [multisensor-can-data-logger](https://github.com/alisaadatpour2003-cmd/multisensor-can-data-logger) |
| Drive integration | MATLAB/Simulink C++ S-functions for FUM APPL torque and EPOS4 velocity | [simulink-drive-sfunction-prototypes](https://github.com/alisaadatpour2003-cmd/simulink-drive-sfunction-prototypes) |
| Motor commissioning | Read-only CAN trace analysis for a physiotherapy servo | [physio-servo-diagnostics](https://github.com/alisaadatpour2003-cmd/physio-servo-diagnostics) |
| Embedded protocol | STM32 USB CDC and Win32 prototypes for the APPL packet format | [appl-serial-protocol](https://github.com/alisaadatpour2003-cmd/appl-serial-protocol) |
| Network integration | TCP/IP to SocketCAN bridge, framing variants and Simulink message packing | [tcp-ip-can-bridge](https://github.com/alisaadatpour2003-cmd/tcp-ip-can-bridge) |
| Simulation | Single-axis quadcopter altitude tracking in MATLAB/Simulink | [drone-altitude-control](https://github.com/alisaadatpour2003-cmd/drone-altitude-control) |
| Estimation | Kalman filtering study and synthetic position and velocity estimator | [kalman-filter-notes](https://github.com/alisaadatpour2003-cmd/kalman-filter-notes) |
| Motor control | PMSM current-loop tuning and field-weakening simulation | [foc-optimization](https://github.com/alisaadatpour2003-cmd/foc-optimization) |
| Numerical methods | MATLAB steady heat-conduction solver with an analytical comparison | [steady-heat-conduction](https://github.com/alisaadatpour2003-cmd/steady-heat-conduction) |

See the [development timeline](TIMELINE.md) for milestones and preserved Git evidence.
