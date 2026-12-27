### Hi, I'm Ryan 👋

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?lines=Vision-and-Language+Navigation;Zero-shot+VLM+Agents;Robot+Navigation+%26+ROS;Failure-first%2C+not+just+success+rate&font=Fira+Code&center=true&width=560&height=45&color=2F81F7&vCenter=true&pause=1000&size=22" alt="Vision-and-Language Navigation · Zero-shot VLM Agents · Robot Navigation & ROS" />
</p>

Undergraduate working on **vision-and-language navigation (VLN)** and
**robot navigation** — how embodied agents understand instructions,
perceive 3D space, and decide where to go next.

My current question: can a general-purpose vision-language model navigate
a real 3D home by following language instructions, **without any
navigation-policy training**? I build runnable experiment systems to
answer that, and I care as much about *why* an agent fails as about its
success rate.

#### 🔭 Featured work

| Project | What it is |
| --- | --- |
| [**vln_study**](https://github.com/RyanYhy/vln_study) | Zero-shot VLM agents for VLN in Habitat + R2R-CE: switchable harness variants (spatial alignment, sub-instruction progress tracking, planner delegation, four-view observation, stuck recovery), failure-first analysis, and step-by-step HTML replay. |
| [**vln-tools**](https://github.com/RyanYhy/vln-tools) | Visualization and reporting tools for VLN experiments — freeze each run's per-step decision evidence into a shareable offline HTML report, because a single SR number can't tell you *which step* went wrong. |
| [**raicom2026**](https://github.com/RyanYhy/raicom2026) | Full ROS stack for the RAICOM 2026 "intelligent reconnaissance" robot: chassis control, LiDAR/IMU fusion, Cartographer localization, visual reconnaissance, and autonomous navigation. |
| [**my_local_planner**](https://github.com/RyanYhy/my_local_planner) | A ROS `move_base` local planner plugin for differential-drive robots — lookahead-point tracking + PID heading control, with OpenCV costmap visualization for debugging. |
| [**visual_mine_avoidance**](https://github.com/RyanYhy/visual_mine_avoidance) | YOLOv8 (ONNX) mine detection + RGB-D 3D localization, injected into the ROS costmap as obstacles for automatic avoidance. |

#### 🧭 What I'm exploring now

- **When should a high-level planner re-check?** Testing whether
  re-checking triggered by instruction-relevant, geometrically grounded
  state changes beats fixed, random, or generic stuck-triggered
  re-checking — at the same total inference budget.
- **Failure taxonomy for zero-shot VLN**: sub-instruction progress not
  updating, seeing the target but not arriving, early/late stopping,
  turning loops, planner/low-level conflicts.

#### 🛠 Tools I work with

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![ROS](https://img.shields.io/badge/ROS-22314E?style=flat&logo=ros&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white)
![Hugo](https://img.shields.io/badge/Hugo-FF4088?style=flat&logo=hugo&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

Habitat · R2R-CE · Matterport3D · VLM APIs · Cartographer · Gazebo

#### ✍️ Writing

Project notes and study logs live on my blog: **[ryan.0412.online](https://ryan.0412.online)** (mirror: [ryan.exp.dog](https://ryan.exp.dog))
