# UAV Curtain-Wall Inspection

An AirSim-based research prototype for UAV route planning, stand-off distance adjustment, and fa莽ade image acquisition in building curtain-wall inspection scenarios.

> 鍩轰簬 AirSim 鐨勬棤浜烘満寤虹瓚骞曞宸℃鐮旂┒鍘熷瀷锛屾兜鐩栬埅绾胯В鏋愩€佸潗鏍囪浆鎹€佽矾寰勮皟鏁淬€佷豢鐪熼琛屼笌鍥惧儚閲囬泦銆?
## Overview

Inspecting high-rise curtain walls manually is time-consuming and can expose operators to safety risks. This project explores a simulation workflow in which a multirotor follows a planned fa莽ade-inspection route and collects visual data for later defect analysis.

The current repository focuses on the **flight and data-acquisition layer**. It converts KML waypoints into AirSim coordinates, adjusts the route using LiDAR-derived distance measurements, executes waypoint flight, and supports manual image or video capture. Experimental controllers and obstacle-avoidance modules are included for further study.

## Key Features

- **KML route parsing** 鈥?reads waypoints, altitude, heading, and gimbal-pitch information from planned routes.
- **Coordinate conversion** 鈥?converts GPS coordinates into a local North-East coordinate system for AirSim execution.
- **Route adjustment** 鈥?translates planned paths to maintain a configurable stand-off distance from the fa莽ade.
- **LiDAR-assisted positioning** 鈥?measures the simulated distance between the UAV and the target surface.
- **Autonomous waypoint flight** 鈥?handles connection, takeoff, route execution, return, landing, and API-control release.
- **Manual acquisition controls** 鈥?supports keyboard flight control, still-image capture, and video recording.
- **Experimental control modules** 鈥?includes Carrot-based trajectory tracking, LQR control, APF avoidance, and multi-UAV scaffolding.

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
  <img src="img/NAP鑸嚎瑙勫垝姝ラ.png" width="620" alt="Route-planning workflow">
  <br>
  <sub>Route-planning workflow used to prepare the inspection path.</sub>
</p>

<p align="center">
  <img src="img/path_point.jpg" width="620" alt="Planned route and adjusted route points">
  <br>
  <sub>Path points before execution and stand-off distance adjustment.</sub>
</p>

The path-processing module uses the takeoff location as a geographic reference, converts each waypoint into local coordinates, estimates the route direction, and applies a lateral or normal offset. During execution, LiDAR measurements can be used to refine the distance between the UAV and the fa莽ade.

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
鈹溾攢鈹€ main.py                     # Main route-execution workflow
鈹溾攢鈹€ keyboard_control.py         # Manual flight and acquisition controls
鈹溾攢鈹€ path.py                     # KML parsing, coordinate conversion, route adjustment
鈹溾攢鈹€ lidar.py                    # LiDAR access and distance measurement
鈹溾攢鈹€ UavAgent.py                 # UAV state and control utilities
鈹溾攢鈹€ airsim_tracking_carrot.py   # Experimental trajectory-tracking controller
鈹溾攢鈹€ airsim_avoid_APF.py         # Experimental APF obstacle-avoidance controller
鈹溾攢鈹€ ObstacleDetection/          # Depth/segmentation obstacle-perception modules
鈹溾攢鈹€ path/                       # Example KML route files
鈹溾攢鈹€ img/                        # Documentation images
鈹斺攢鈹€ requirements.txt            # Python dependencies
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
| Fa莽ade-defect recognition model | Not included in this repository |
| Real-world flight validation | Not included |

## Limitations and Safety

- This repository is a **research and simulation prototype**, not a production flight-control system.
- Several controller and obstacle-avoidance calls are retained as experimental modules and are not enabled in the default execution path.
- AirSim scene names, vehicle names, KML paths, sensor configuration, and geographic reference values may need to be adjusted before running.
- Do not deploy the code on real aircraft without independent safety review, testing, regulatory compliance, and fail-safe design.

## 涓枃绠€浠?
鏈」鐩潰鍚戝缓绛戝箷澧欏贰妫€鍦烘櫙锛岀爺绌舵棤浜烘満鍦?AirSim 浠跨湡鐜涓殑鑸嚎鎵ц鍜屽浘鍍忛噰闆嗘祦绋嬨€傜郴缁熻兘澶熻鍙?KML 鑸偣锛屽皢 GPS 鍧愭爣杞崲涓烘湰鍦板潗鏍囷紝缁撳悎 LiDAR 璺濈瀵硅埅绾胯繘琛岃皟鏁达紝骞跺畬鎴愯捣椋炪€佽埅鐐归琛屻€佽繑鑸€侀檷钀戒互鍙婂浘鍍忔垨瑙嗛閲囬泦銆?
褰撳墠浠撳簱鐨勯噸鐐规槸**鑸嚎涓庢暟鎹噰闆嗗眰**锛屼笉鍖呭惈瀹屾暣鐨勫箷澧欑己闄疯瘑鍒ā鍨嬶紝涔熸湭瀹屾垚鐪熷疄鏃犱汉鏈洪琛岄獙璇併€侰arrot銆丩QR銆佷汉宸ュ娍鍦洪伩闅滃拰澶氭満鎵ц浠ｇ爜浣滀负瀹為獙妯″潡淇濈暀锛屼究浜庡悗缁爺绌跺拰鎵╁睍銆?
## References

- [Microsoft AirSim](https://github.com/microsoft/AirSim)
- [AirSim documentation](https://microsoft.github.io/AirSim/)
