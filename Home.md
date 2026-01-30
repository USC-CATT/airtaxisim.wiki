# Welcome to the eVTOL Testbed wiki!

eVTOL Testbed is a simulation project designed to **test autonomous flying taxis** (also known as **eVTOL** - electric Vertical Take-Off and Landing aircraft) in realistic urban environments before they fly in the real world.

Imagine trying to build a self-driving car, but for aircraft that can take off like a helicopter and fly through city skyscrapers — you can't just test it in the real world because crashes would be catastrophic. **This simulator solves that problem by creating a virtual city where researchers can safely test how these air taxis perceive obstacles, plan safe flight paths, and land on helipads.**

The project combines several technologies: 
- **CARLA (an open-source driving simulator built on Unreal Engine)** provides the photorealistic 3D urban environment with buildings, roads, and pedestrians.
- **ROS2 (Robot Operating System 2)** acts as the communication bridge, allowing different software modules to talk to each other through a publish-subscribe messaging system.
- **JAX** powers the high-fidelity aircraft physics simulation (JaxGUAM), calculating how the aircraft moves based on aerodynamics and control inputs.
- **YOLOv5/v8** neural networks handle computer vision to detect helipads and obstacles from camera feeds.
- **LiDAR sensors (simulated)** provide 3D point cloud data for obstacle detection.
- A* **pathfinding algorithms** compute collision-free routes through the city.
- Everything runs in **Docker containers**.
- The system can simulate multiple sensors (6 cameras, 6 LiDARs), dynamic traffic, pedestrians, and even adversarial objects to stress-test the autonomous systems.
