# Gesture-Based Robot Control

**Vision-based human–robot interaction for OpenManipulator-X pick-and-place tasks**

Academic team project | Robotics | MSc Mechatronics Engineering | Politecnico di Torino | 2025–2026

[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/) ![ROS](https://img.shields.io/badge/ROS-Noetic-22314E) ![Gazebo](https://img.shields.io/badge/Gazebo-Simulation-orange) ![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand_Tracking-009688) ![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8) ![Docker](https://img.shields.io/badge/Docker-Environment-2496ED)

## Overview

This project explores hands-free-controller interaction with a 4-DOF OpenManipulator-X robotic arm using a standard RGB webcam. An operator points at an object with the index finger and confirms the selection by extending the thumb. The framework translates hand gestures into Cartesian targets and executes pick-and-place operations in a simulated workcell.

The engineering challenge is to mitigate hand tremor and pointing errors during gesture confirmation, while rejecting invalid targets and providing visual feedback.

**[Watch the original project demonstration](https://www.youtube.com/watch?v=aQiPd1rBwCM)**

## Key engineering features

- **Hand tracking:** MediaPipe landmarks and geometric depth estimation from a monocular camera.
- **Signal processing:** moving-average filtering of the pointing direction.
- **Assisted aiming:** contour-based target selection using OpenCV and a calibrated tolerance of approximately 54 mm.
- **Robot kinematics:** analytical inverse kinematics with forward-kinematics consistency and workspace reachability checks.
- **Motion planning:** decoupled approach and descent trajectories for object handling.
- **ROS integration:** modular nodes, topic-based communication and Gazebo simulation.
- **Stop and recovery logic:** an open-palm gesture interrupts motion; a manual reset releases the latched software stop.

## System architecture

![System architecture and information flow](docs/architecture.png)

The pipeline combines webcam perception, geometric projection, overhead-camera target detection and robot control.

| Module | Responsibility |
| --- | --- |
| `scripts/sensor_3d.py` | Hand landmarks, gesture recognition and pointing-vector filtering |
| `scripts/pointer_gazebo.py` | Projection onto the workbench plane and workspace checks |
| `scripts/camera_sensor.py` | Object contours, assisted aiming and target validation |
| `scripts/controller.py` | Inverse kinematics, reachability checks, trajectory execution and stop logic |
| `launch/simulation.launch` | Gazebo environment and robot initialization |
| `worlds/simulation.world` | Simulated workcell and overhead camera |

## Results and limitations

The original team report describes simulation-based validation of gesture-driven pick-and-place, assisted aiming, rejection of invalid targets and stop/reset behavior.

| Parameter | Implementation / reported value |
| --- | --- |
| Robot degrees of freedom | 4 (arm) |
| Controller rate | 50 Hz configured in code |
| Assisted-aiming tolerance | 30 pixels at 554.25 pixels/m (approximately 54 mm) |
| Gazebo overhead camera | 30 Hz configured in the world file |

The tolerance is measured relative to object contours in the implementation. These values are configuration parameters, not measured accuracy, latency or success-rate benchmarks. No quantitative benchmark dataset is included.

Validation was limited to simulation under nominal lighting conditions. Depth is estimated rather than directly measured, and grasping is simplified using a virtual link attachment. The gesture-triggered stop is an experimental software function, not a certified industrial safety mechanism.

## Repository structure

```text
gesture-based-robot-control/
├── docs/                 # Architecture and academic report
├── launch/               # ROS launch configuration
├── scripts/              # Python ROS nodes
├── worlds/               # Gazebo workcell
├── .gitignore
├── AUTHORS.md
├── CMakeLists.txt
├── package.xml
├── requirements.txt
└── README.md
```

## Reproduction guide

The original environment used ROS Noetic, Gazebo and Docker (`osrf/ros:noetic-desktop-full`), with webcam access and graphical display forwarding. A Dockerfile is not included. The following steps reproduce the documented setup in an already configured ROS Noetic Linux environment or container, with network access, Git, Catkin, rosdep and pip available.

**Status:** the reorganized repository has undergone static checks, but the Catkin build and end-to-end simulation have not been re-tested. Dependency compatibility may require adjustments, especially with the legacy ROS Noetic environment. Do not treat the commands as a verified installation recipe.

### 1. Prepare the workspace

After publication, clone this repository as shown below (or copy the extracted project directory into `~/catkin_ws/src/UR5_project_10`). The historical internal ROS package name is retained for compatibility.

```bash
source /opt/ros/noetic/setup.bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone https://github.com/Francesco-Leopizzi/gesture-based-robot-control.git UR5_project_10
```

### 2. Install external ROS dependencies

The original documentation records the following repositories and revisions. The commands pin those revisions rather than assuming that the latest branch contents remain compatible.

```bash
git clone -b noetic https://github.com/ROBOTIS-GIT/open_manipulator.git
git -C open_manipulator checkout 8cb9c5e
git clone -b noetic https://github.com/ROBOTIS-GIT/open_manipulator_dependencies.git
git -C open_manipulator_dependencies checkout ed3a162
git clone -b noetic-devel https://github.com/ROBOTIS-GIT/open_manipulator_simulations.git
git -C open_manipulator_simulations checkout 088db0c
git clone -b noetic https://github.com/ROBOTIS-GIT/robotis_manipulator.git
git -C robotis_manipulator checkout 7023c35
git clone -b melodic-devel https://github.com/pal-robotics/gazebo_ros_link_attacher.git
git -C gazebo_ros_link_attacher checkout 1d170c4
```

### 3. Install dependencies and build

In the original container environment, using root privileges for apt as needed:

```bash
apt update && apt install -y python3-tk
python3 -m pip install -r UR5_project_10/requirements.txt
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src -r -y
catkin_make
source devel/setup.bash
```

### 4. Launch the simulation

In each terminal, source `~/catkin_ws/devel/setup.bash` before running commands. Start the ROS master, then Gazebo, then each Python node in separate terminals.

```bash
roscore
```

```bash
roslaunch UR5_project_10 simulation.launch
```

```bash
rosrun UR5_project_10 pointer_gazebo.py
rosrun UR5_project_10 sensor_3d.py
rosrun UR5_project_10 camera_sensor.py
rosrun UR5_project_10 controller.py
```

Run the four `rosrun` commands in **four separate terminals**, not sequentially in one shell. The webcam must be visible to the Linux environment (the sensor opens device index 0 using V4L2); Windows/WSL2 users may need USB passthrough and display forwarding.

### 5. Interact with the simulated robot

Point at a target with your index finger and extend your thumb to confirm. An open palm triggers the software stop. Press Enter in the sensor or controller terminal to reset the latched stop. Operate only in the simulated environment described here.

## Documentation

- [Academic project report (PDF)](docs/project-report.pdf)
- [System architecture diagram](docs/architecture.png)
- [Project authors and attribution](AUTHORS.md)

## Authors and academic context

Developed collaboratively for the Robotics course at Politecnico di Torino by Mauro Barile, Francesco Leopizzi, Antonio Marinelli and Antonio Tarantini.

This repository is Francesco Leopizzi's portfolio copy of the group project. 

## Reference

M. Cornak, M. Tolgyessy and P. Hubinsky, *Innovative Collaborative Method for Interaction between a Human Operator and Robotic Manipulator Using Pointing Gestures*.
