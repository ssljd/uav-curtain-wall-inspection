# UAV Curtain-Wall Inspection

An AirSim-based research prototype for UAV route planning, stand-off distance adjustment, and facade image acquisition in building curtain-wall inspection scenarios.

> 基于 AirSim 的无人机建筑幕墙巡检研究原型，涵盖航线解析、坐标转换、路径调整、仿真飞行与图像采集。

## Overview

Inspecting high-rise curtain walls manually is time-consuming and can expose operators to safety risks. This project explores a simulation workflow in which a multirotor follows a planned facade-inspection route and collects visual data for subsequent defect analysis.

The repository focuses on the **flight and data-acquisition layer**. It converts KML waypoints into AirSim coordinates, adjusts the route using LiDAR-derived distance measurements, executes waypoint flight, and supports manual image or video capture. Experimental controllers and obstacle-avoidance modules are also retained for further study.

## Key Features

- **KML route parsing** - reads waypoints, altitude, heading, and gimbal-pitch information from planned routes.
- **Coordinate conversion** - converts GPS coordinates into a local North-East coordinate system for AirSim execution.
- **Route adjustment** - translates planned paths to maintain a configurable stand-off distance from the facade.
- **LiDAR-assisted positioning** - measures the simulated distance between the UAV and the target surface.
- **Autonomous waypoint flight** - handles connection, takeoff, route execution, return, landing, and API-control release.
- **Manual acquisition controls** - supports keyboard flight control, still-image capture, and video recording.
- **Experimental control modules** - includes Carrot-based trajectory tracking, LQR control, APF avoidance, and multi-UAV scaffolding.

## Workflow

```text
KML flight plan
      |
      v
Waypoint and camera-parameter parsing
      |
      v
GPS-to-local coordinate conversion
      |
      v
Route offset and LiDAR distance adjustment
      |
      v
AirSim waypoint execution
      |
      v
Image / video acquisition
```

## Route Planning and Adjustment

<p align="center">
  <img src="img/NAP%E8%88%AA%E7%BA%BF%E8%A7%84%E5%88%92%E6%AD%A5%E9%AA%A4.png" width="620" alt="Route-planning workflow">
  <br>
  <sub>Route-planning workflow used to prepare the inspection path.</sub>
</p>

<p align="center">
  <img src="img/path_point.jpg" width="620" alt="Planned route and adjusted route points">
  <br>
  <sub>Path points before execution and stand-off distance adjustment.</sub>
</p>

The path-processing module uses the takeoff location as a geographic reference, converts each waypoint into local coordinates, estimates the route direction, and applies a lateral or normal offset. During execution, LiDAR measurements can be used to refine the distance between the UAV and the facade.

## Demonstrations

| Demo | Link |
|---|---|
| UAV route planning and curtain-wall image acquisition | [Watch on Bilibili](https://www.bilibili.com/video/BV11h4y1f7dh/) |
| Multi-threaded UAV route execution and acquisition | [Watch on Bilibili](https://www.bilibili.com/video/BV1th4y177Ng/) |

## Technology Stack

- Python
- Microsoft AirSim
- OpenCV and Pillow
- NumPy and SciPy
- Beautiful Soup for KML/XML parsing
- LiDAR, depth, and segmentation data from AirSim

## Repository Structure

```text
.
|-- main.py                     # Main route-execution workflow
|-- keyboard_control.py         # Manual flight and acquisition controls
|-- path.py                     # KML parsing, coordinate conversion, route adjustment
|-- lidar.py                    # LiDAR access and distance measurement
|-- UavAgent.py                 # UAV state and control utilities
|-- airsim_tracking_carrot.py   # Experimental trajectory-tracking controller
|-- airsim_avoid_APF.py         # Experimental APF obstacle-avoidance controller
|-- ObstacleDetection/          # Depth/segmentation obstacle-perception modules
|-- path/                       # Example KML route files
|-- img/                        # Documentation images
`-- requirements.txt            # Python dependencies
```

## Installation

### Prerequisites

1. A working [Microsoft AirSim](https://github.com/microsoft/AirSim) multirotor environment.
2. Python and pip.
3. An AirSim scene configured with the vehicle, cameras, and sensors required by the selected script.

### Set up the project

```bash
git clone https://github.com/ssljd/uav-curtain-wall-inspection.git
cd uav-curtain-wall-inspection
pip install -r requirements.txt
```

## Usage

### Planned route execution

1. Start the AirSim simulation environment.
2. Check the KML path configured in `main.py`.
3. Review the reference GPS position, target distance, camera, and yaw settings.
4. Run:

```bash
python main.py
```

### Manual control and acquisition

```bash
python keyboard_control.py
```

| Key | Action |
|---|---|
| `K` / `L` | Acquire control and take off / land and release control |
| `W` `A` `S` `D` | Move forward, left, backward, and right |
| Arrow keys | Adjust altitude and yaw |
| `Enter` | Capture an image |
| `R` / `Q` | Start / stop recording |

## Implementation Status

| Area | Status |
|---|---|
| KML parsing and waypoint extraction | Implemented |
| GPS-to-local coordinate conversion | Implemented |
| Route translation and LiDAR distance adjustment | Implemented |
| AirSim takeoff, waypoint flight, return, and landing | Implemented |
| Keyboard flight and image/video acquisition | Implemented |
| Depth and segmentation-based obstacle perception | Experimental |
| Carrot, LQR, and APF control modules | Experimental |
| Multi-UAV execution | Experimental scaffold |
| Facade-defect recognition model | Not included in this repository |
| Real-world flight validation | Not included |

## Limitations and Safety

- This repository is a **research and simulation prototype**, not a production flight-control system.
- Several controller and obstacle-avoidance calls are retained as experimental modules and are not enabled in the default execution path.
- AirSim scene names, vehicle names, KML paths, sensor configuration, and geographic reference values may need to be adjusted before running.
- Do not deploy the code on real aircraft without independent safety review, testing, regulatory compliance, and fail-safe design.

## 中文简介

本项目面向建筑幕墙巡检场景，研究无人机在 AirSim 仿真环境中的航线执行和图像采集流程。系统能够读取 KML 航点，将 GPS 坐标转换为本地坐标，结合 LiDAR 距离对航线进行调整，并完成起飞、航点飞行、返航、降落以及图像或视频采集。

当前仓库的重点是**航线与数据采集层**，不包含完整的幕墙缺陷识别模型，也未完成真实无人机飞行验证。Carrot、LQR、人工势场避障和多机执行代码作为实验模块保留，便于后续研究和扩展。

## References

- [Microsoft AirSim](https://github.com/microsoft/AirSim)
- [AirSim documentation](https://microsoft.github.io/AirSim/)
