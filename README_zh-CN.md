# 无人机建筑幕墙巡检

[English](README.md) | [简体中文](README_zh-CN.md)

基于 AirSim 的无人机建筑幕墙巡检研究原型，涵盖航线解析、坐标转换、路径调整、仿真飞行与图像采集。

## 项目概述

传统的高层建筑幕墙人工巡检耗时较长，并可能使作业人员面临高空作业风险。本项目面向建筑幕墙巡检场景，研究多旋翼无人机按照预设航线执行仿真飞行并采集视觉数据的完整流程，为后续幕墙缺陷分析提供数据基础。

当前仓库主要实现**飞行与数据采集层**：读取 KML 航点并转换为 AirSim 本地坐标，结合 LiDAR 测距结果调整航线，执行航点飞行，并支持手动图像拍摄和视频录制。仓库中同时保留了若干实验性控制器和避障模块，用于后续研究与扩展。

## 主要功能

- **KML 航线解析** - 读取规划航线中的航点、飞行高度、航向角和云台俯仰角等信息。
- **坐标转换** - 将 GPS 坐标转换为 AirSim 可执行的局部北东坐标。
- **航线调整** - 对规划路径进行平移，使无人机与建筑立面保持可配置的作业距离。
- **LiDAR 辅助定位** - 测量仿真环境中无人机与目标表面之间的距离。
- **自主航点飞行** - 完成连接、起飞、航线执行、返航、降落及 API 控制权释放。
- **手动采集控制** - 支持键盘飞行控制、单张图像采集和视频录制。
- **实验性控制模块** - 包含基于 Carrot 的轨迹跟踪、LQR 控制、人工势场避障和多无人机执行框架。

## 系统流程

```text
KML 航线文件
      |
      v
航点与相机参数解析
      |
      v
GPS 坐标转换为本地坐标
      |
      v
路径偏移与 LiDAR 距离调整
      |
      v
AirSim 航点飞行
      |
      v
图像 / 视频采集
```

## 航线规划与调整

<p align="center">
  <img src="img/NAP%E8%88%AA%E7%BA%BF%E8%A7%84%E5%88%92%E6%AD%A5%E9%AA%A4.png" width="620" alt="航线规划流程">
  <br>
  <sub>用于生成幕墙巡检路径的航线规划流程。</sub>
</p>

<p align="center">
  <img src="img/path_point.jpg" width="620" alt="规划航点与调整后的航点">
  <br>
  <sub>执行前的路径航点与作业距离调整结果。</sub>
</p>

路径处理模块以起飞位置作为地理坐标参考，将各航点转换为本地坐标，估计航线方向，并施加横向或法向偏移。在执行过程中，还可以利用 LiDAR 测距结果进一步调整无人机与建筑立面之间的距离。

## 演示视频

| 演示内容 | 链接 |
|---|---|
| 无人机航线规划与幕墙图像采集 | [在哔哩哔哩观看](https://www.bilibili.com/video/BV11h4y1f7dh/) |
| 多线程无人机航线执行与数据采集 | [在哔哩哔哩观看](https://www.bilibili.com/video/BV1th4y177Ng/) |

## 技术栈

- Python
- Microsoft AirSim
- OpenCV 与 Pillow
- NumPy 与 SciPy
- Beautiful Soup，用于解析 KML/XML 文件
- AirSim 提供的 LiDAR、深度图与语义分割数据

## 仓库结构

```text
.
|-- main.py                     # 航线执行主流程
|-- keyboard_control.py         # 手动飞行与数据采集控制
|-- path.py                     # KML 解析、坐标转换与航线调整
|-- lidar.py                    # LiDAR 数据读取与距离测量
|-- UavAgent.py                 # 无人机状态和控制工具
|-- airsim_tracking_carrot.py   # 实验性轨迹跟踪控制器
|-- airsim_avoid_APF.py         # 实验性人工势场避障控制器
|-- ObstacleDetection/          # 基于深度图和分割图的障碍感知模块
|-- path/                       # KML 航线示例文件
|-- img/                        # 项目文档图片
`-- requirements.txt            # Python 依赖
```

## 安装说明

### 环境要求

1. 可正常运行的 [Microsoft AirSim](https://github.com/microsoft/AirSim) 多旋翼仿真环境。
2. Python 与 pip。
3. 已配置所需无人机、相机和传感器的 AirSim 仿真场景。

### 安装项目

```bash
git clone https://github.com/ssljd/uav-curtain-wall-inspection.git
cd uav-curtain-wall-inspection
pip install -r requirements.txt
```

## 使用方法

### 执行规划航线

1. 启动 AirSim 仿真环境。
2. 检查 `main.py` 中配置的 KML 航线文件路径。
3. 根据仿真场景核对参考 GPS 坐标、目标距离、相机参数和航向角设置。
4. 运行：

```bash
python main.py
```

### 手动控制与数据采集

```bash
python keyboard_control.py
```

| 按键 | 功能 |
|---|---|
| `K` / `L` | 获取控制权并起飞 / 降落并释放控制权 |
| `W` `A` `S` `D` | 前进、左移、后退和右移 |
| 方向键 | 调整高度和航向角 |
| `Enter` | 采集单张图像 |
| `R` / `Q` | 开始 / 停止视频录制 |

## 实现状态

| 功能模块 | 状态 |
|---|---|
| KML 解析与航点提取 | 已实现 |
| GPS 坐标到本地坐标的转换 | 已实现 |
| 航线平移与 LiDAR 距离调整 | 已实现 |
| AirSim 起飞、航点飞行、返航与降落 | 已实现 |
| 键盘飞行控制与图像/视频采集 | 已实现 |
| 基于深度图和语义分割的障碍感知 | 实验性功能 |
| Carrot、LQR 与人工势场控制模块 | 实验性功能 |
| 多无人机协同执行 | 实验性框架 |
| 幕墙缺陷识别模型 | 本仓库未包含 |
| 真实无人机飞行验证 | 尚未完成 |

## 局限性与安全说明

- 本仓库属于**研究与仿真原型**，不是可直接用于生产环境的飞行控制系统。
- 部分控制器和避障模块仍处于实验阶段，默认执行流程中未启用相关调用。
- 运行前可能需要根据实际仿真场景调整 AirSim 场景名称、无人机名称、KML 路径、传感器配置和地理坐标参考值。
- 在未经过独立安全评审、充分测试、法规合规检查和失效保护设计前，请勿将本项目代码直接部署到真实飞行器。

## 参考资料

- [Microsoft AirSim](https://github.com/microsoft/AirSim)
- [AirSim 官方文档](https://microsoft.github.io/AirSim/)
