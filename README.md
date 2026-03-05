# 👁️ RealSense Vision Robot

This project implements **3D Depth Sensing** using an Intel RealSense camera to provide spatial awareness for a robotic platform.

### 📌 Technical Scope
- **Depth Mapping:** Utilizing stereo vision to generate real-time point clouds.
- **Object Localization:** Identifying (X, Y, Z) coordinates of obstacles in the robot's path.
- **Python Integration:** Leveraging `pyrealsense2` for high-speed frame processing.

### 🛠️ Hardware Stack
- **Camera:** Intel RealSense D435 (or D415/D455)
- **Host Controller:** Raspberry Pi 4 / Jetson Nano
- **Secondary MCU:** ESP32 (MicroPython) for motor actuation via Serial communication.

### ⚙️ Software Architecture
1. **Vision Node:** Python script fetches depth frames and filters for objects within a "danger zone" (e.g., < 1 meter).
2. **Data Pipeline:** Extracted coordinates are sent via UART to the MicroPython controller.
3. **Execution:** The MicroPython logic triggers avoidance maneuvers based on the incoming vision data.

### 📅 Roadmap
- [x] Repository initialized and SDK requirements defined.
- [ ] Establish `librealsense` environment on host controller.
- [ ] Implement basic depth-to-distance stream script.
- [ ] Create Python-to-MicroPython communication bridge.
