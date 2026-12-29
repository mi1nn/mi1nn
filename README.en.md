## 👋 min · ROS 2 Robotics SW Engineer

I build ROS 2 software for cobot force control, AMR autonomous navigation, and Isaac Sim simulations.
After studying Mechanical Engineering and working as a Field Engineer at an AI healthcare startup (on-site solution deployment & server troubleshooting), I now work as a **ROS 2 Robotics TA Intern at Doosan Robotics ROKEY Bootcamp Training Center (SparkX)**.

🇰🇷 [한국어](README.md) · 📫 [Email](mailto:alekdi8gm30@gmail.com)

## 🚀 Projects

Click a project for a 30-second summary, demo GIFs, and key engineering trade-offs.

| Project | Results & Key Numbers | My Role | Links |
|---|---|---|---|
| **[Satellite Mission Extension](projects/satellite-mission-extension-system.md)** | Isaac Sim 5.0 · Stationary docking **20/20**, predictive controller for 3,000 kg payload swing (speed-limit tuning cut alignment **41→27 s** in a lightweight numerical simulation, not Isaac Sim) | Env setup, docking control | [Code](https://github.com/mi1nn/satellite-mission-extension-system) |
| **[Overwatch AMR](projects/overwatch-amr.md)** | TurtleBot 4 · 1.0 m target following distance: **median 0.93 m**, within 0.7–1.3 m **79%** of the time, 6-model YOLO benchmark selecting **YOLO26n (3.17 ms)** | AMR vision, homography, chase | [Code](https://github.com/mi1nn/overwatch-amr) |
| **[Assembly-Cobot](projects/assembly-cobot.md)** | Doosan M0609 · Camera-free force/torque-controlled assembly (25-point, 0.3 mm retry on failed insertion) + ROS 2 Action / PostgreSQL 3-tier architecture | PM, system architecture | [Code](https://github.com/mi1nn/assembly-cobot) |
| **[Disaster Kit Assembly](projects/disaster-kit-assembly.md)** | Doosan M0609 · **22 full-process runs on a real robot** (voice commands parsed **22/22**, longest continuous run 1 h 13 min), improved OctoMap collision environment | Interfaces, voice/vision, integration | [Code](https://github.com/mi1nn/voice-controlled-kit-assembly) |

## 🛠 Tech Stacks

<img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2"/> <img src="https://img.shields.io/badge/Nav2-22314E?style=flat-square&logo=ros&logoColor=white" alt="Nav2"/> <img src="https://img.shields.io/badge/MoveIt%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="MoveIt 2"/> <img src="https://img.shields.io/badge/Isaac%20Sim-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Isaac Sim"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>

## 📚 Background

- **Doosan Robotics ROKEY Bootcamp Training Center (SparkX)** — TA Intern (Nov 2026 –)
  <details>
  <summary>Key work (3 PRs merged)</summary>

  - Implemented keyboard teleoperation for the Doosan M0609 cobot's teach-pendant package ([r2g-jog](https://github.com/PHYSICAL-AI-VICTOR/r2g-jog/pull/1)) using asynchronous DRL (Doosan Robot Language) velocity control (`speedl`)
  - Extended the next-cohort reference package (robot_cafe_system)
    - Web–robot integration over Flask–rosbridge (WebSocket), with immediate stop and pause during motion by splitting ROS 2 nodes into callback groups on a MultiThreadedExecutor ([PR #3](https://github.com/ahnisinc/robot_cafe_system/pull/3))
    - Integrated YOLO11n-seg cup detection (team model), point-cloud cup pose and 3D grasp point estimation, a real-robot grasping pipeline, and Whisper voice ordering ([PR #5](https://github.com/ahnisinc/robot_cafe_system/pull/5))
    - Added a C++ OctoMap node that excludes the target cup and checks the path for obstacles before moving ([PR #5](https://github.com/ahnisinc/robot_cafe_system/pull/5))
  - Troubleshot ROS 2 multi-host communication and dev environments
    - Diagnosed and fixed laptops that could not talk to each other by checking network reachability (ping), DDS (`RMW_IMPLEMENTATION`), and `ROS_DOMAIN_ID` step by step
  - Technical support and issue tracking for 8 student team projects in the robotics AI bootcamp
  - Technical evaluation of students' final projects (completeness, correctness, safety, and sustained operation)

  </details>
- **Doosan Robotics ROKEY AI Bootcamp** — Completed the ROS 2 cobot and AMR development track
- **AI healthcare startup** — CS / Field Engineer: on-site deployment, server operations and maintenance, technical support (Oct 2025 – Mar 2026)
- **K-Move Future Mobility Quality Management Program (620 hours)** — ISO 9001/14001/45001, IATF 16949, business English
- **B.S. in Mechanical Engineering** — Dynamics, thermodynamics, fluid mechanics, solid mechanics, engineering mathematics, kinematics, numerical analysis, mechanical vibration
- **Working Holiday, New Zealand** — Customer service in English
