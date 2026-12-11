# Hi, I'm PhanAnh1001

Full-stack engineer (12 years) moving into AI and robotics; I work solo, lean heavily on AI assistance, and publish small, reproducible measurements.

## Projects

All numbers are from simulation or emulation on public data unless noted; each repo lists its limitations.

| Project | Question | Main result | Stack |
|---|---|---|---|
| [ros2-dds-lossy-network-bench](https://github.com/PhanAnh1001/ros2-dds-lossy-network-bench) | How do Fast DDS, Cyclone DDS and Zenoh behave on a 64 B / 20 Hz command topic under packet loss? | Emulated `tc netem` burst loss (~5 %), 12,000 messages per cell: all three reliable configs delivered 12,000/12,000; median p95 18.4 ms (Cyclone), 31.9 ms (Fast DDS, 15 ms heartbeat), 54.6 ms (Fast DDS, 50 ms heartbeat). Not real Wi-Fi. | ROS 2 Jazzy, Docker, netem |
| [so101-servo-sysid-mujoco](https://github.com/PhanAnh1001/so101-servo-sysid-mujoco) | Can a servo model identified from a public LeRobot dataset improve SO-101 simulation? | Beats a hand-picked actuator by 57-94 % RMS on 5 of 6 joints (dataset 1). On a second dataset the identified dynamics add only 6.1-14.0 % over a ~133 ms delay + offset baseline, so the pre-registered verdict is STOP. | MuJoCo, Python, LeRobot data |
| [g1-fall-warning-mujoco](https://github.com/PhanAnh1001/g1-fall-warning-mujoco) | Can IMU + encoder signals warn a pushed, walking Unitree G1 before it falls? | Simulation: median lead 320 ms, 0.34 false alarms/min, 3/875 falls missed (Wilson 95 % CI 0.12-1.00 %). Same tier as SafeFall in its units (FAR 0.010 %), different test set, not head-to-head. | MuJoCo, gradient boosting |
| [vietnamese-asr-noise-bench](https://github.com/PhanAnh1001/vietnamese-asr-noise-bench) | How much does synthetic noise hurt Vietnamese ASR, VAD and intent accuracy? | PhoWhisper-small on 760 VIVOS sentences: WER 6.25 % clean, 7.16 % pink 10 dB, 15.89 % babble 5 dB. Intent accuracy 74.2 % to 63.9 % at pink 5 dB (XLM-R, 543 sentences). | PhoWhisper, Silero/TEN VAD, XLM-R |

## How I work

- Thresholds are written down before I run anything, and the verdict follows them, including "stop".
- Confidence intervals are bootstrapped by speaker, not by sentence; in the ASR bench this is 2-3 times wider.
- Negative results stay in the README: a missed pre-registered criterion (my sample size was too small), a protective posture that did not make falls safer, and a servo model that is not worth more than delay + offset.
- Every repo states what is simulated, what is not validated, and how to reproduce it.
