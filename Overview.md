# AirTaxiSim Repository Overview and Architecture

## Overview

AirTaxiSim is an end-to-end simulation framework for autonomous air taxis, designed to model and analyze the complexities of autonomous air taxi operations in dynamic and cluttered urban environments. The simulator integrates high-fidelity physical models of VTOL (Vertical Take-Off and Landing) vehicles in photo-realistic urban environments built on CARLA.

**Repository:** https://github.com/USC-CATT/airtaxisim

## Repository Structure

```
airtaxisim/
├── configs/           # YAML configuration files for scenarios
├── docker/            # Docker configurations and compose files
├── env_sim/           # CARLA environment simulation
├── ground_station/    # Ground station service
├── media/             # Images and logos
├── msg/               # Custom ROS message definitions
├── path_planner/      # Path planning algorithms
├── perception/        # Perception pipeline (YOLOv5, depth clustering)
├── sim_control/       # Simulation control and monitoring
├── tests/             # Test suites
├── utils/             # Shared utilities
├── vehicles/          # Vehicle models (GUAM, MiniHawk)
├── rraaa.py           # Main entry script
├── README.md          # Documentation
└── VERSION            # Version information
```

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AirTaxiSim Architecture                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                         HOST MACHINE                                │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │                    Host Scripts (rraaa.py)                  │   │   │
│   │   │  • Configuration Parsing      • Results Aggregation         │   │   │
│   │   │  • Container Orchestration    • Logging                     │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                              Docker Compose                                 │
│                                      │                                      │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                      DOCKER NETWORK (ROS)                           │   │
│   │                                                                     │   │
│   │   ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌──────────────────┐    │   │
│   │   │Environment│ │Perception │ │  Vehicle  │ │  Ground Station  │    │   │
│   │   │  (CARLA)  │ │           │ │& Planning │ │                  │    │   │
│   │   └─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └────────┬─────────┘    │   │
│   │         │             │             │                │              │   │
│   │         └─────────────┴─────────────┴────────────────┘              │   │
│   │                           ROS Topics                                │   │
│   │                                                                     │   │
│   │   ┌────────────────────────────────────────────────────────────┐    │   │
│   │   │                    Simulation Control                      │    │   │
│   │   │  • Mission Monitoring  • Recording  • Host Communication   │    │   │
│   │   └────────────────────────────────────────────────────────────┘    │   │
│   │                                                                     │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Docker Architecture

### Containerized Services

AirTaxiSim uses Docker containers to encapsulate all components (except host scripts), providing isolation, portability, and modularity.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Docker Architecture                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │                           docker-compose.yml                            │
│  └─────────────────────────────────────────────────────────────────────────┘│
│                                      │                                      │
│  ┌───────────────────────────────────┼───────────────────────────────────┐  │
│  │                          Docker Network                               │  │
│  │                               (ROS)                                   │  │
│  │                                                                       │  │
│  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────────────┐   │  │
│  │  │   environment  │  │   perception   │  │   vehicle_planning     │   │  │
│  │  │   ───────────  │  │   ──────────   │  │   ─────────────────    │   │  │
│  │  │  • CARLA 0.9.15│  │  • YOLOv5      │  │  • GUAM/MiniHawk       │   │  │
│  │  │  • Sensors     │  │  • Depth Clust │  │  • A*/RRT Planner      │   │  │
│  │  │                │  │  • Octomap     │  │  • Controller          │   │  │
│  │  │                │  │                │  │                        │   │  │
│  │  └────────────────┘  └────────────────┘  └────────────────────────┘   │  │
│  │                                                                       │  │
│  │  ┌────────────────┐  ┌────────────────────────────────────────────┐   │  │
│  │  │ ground_station │  │              sim_control                   │   │  │
│  │  │ ────────────── │  │              ───────────                   │   │  │
│  │  │ • Mission Ctrl │  │  • Monitoring      • Recording             │   │  │
│  │  │ • Target Set   │  │  • Metrics         • Host Communication    │   │  │
│  │  └────────────────┘  └────────────────────────────────────────────┘   │  │
│  │                                                                       │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│  Volume Mounts:                                                             │
│  ├── ./configs:/app/configs:ro                                              │
│  ├── ./utils:/app/utils:ro                                                  │
│  ├── ./logs:/app/logs:rw                                                    │
│  └── ./recordings:/app/recordings:rw                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Docker Compose Configuration

```yaml
version: '3.8'

services:
  environment:
    build: ./env_sim
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
    networks:
      - airtaxisim_network
    volumes:
      - ./configs:/app/configs:ro
      
  perception:
    build: ./perception
    runtime: nvidia
    depends_on:
      - environment
    networks:
      - airtaxisim_network
      
  vehicle_planning:
    build: ./vehicles
    depends_on:
      - perception
    networks:
      - airtaxisim_network
      
  ground_station:
    build: ./ground_station
    networks:
      - airtaxisim_network
      
  sim_control:
    build: ./sim_control
    depends_on:
      - environment
      - perception
      - vehicle_planning
      - ground_station
    networks:
      - airtaxisim_network
    volumes:
      - ./logs:/app/logs:rw
      - ./recordings:/app/recordings:rw

networks:
  airtaxisim_network:
    driver: bridge
```

### Container Startup Sequence

```
┌─────────────────────────────────────────────────────────────────┐
│                  Container Startup Sequence                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Host Script Initialization                                  │
│     └──► Parse configuration file                               │
│     └──► Determine required services                            │
│                                                                 │
│  2. Network Creation                                            │
│     └──► Create Docker bridge network #comment add details here │
│                                                                 │
│  3. Service Startup (ordered by dependencies)                   │
│     └──► environment (CARLA)                                    │
│         └──► perception                                         │
│             └──► vehicle_planning                               │
│                 └──► ground_station                             │
│                     └──► sim_control                            │
│                                                                 │
│  4. Health Checks                                               │
│     └──► Verify all services running                            │
│     └──► Verify ROS master available                            │
│                                                                 │
│  5. Simulation Start                                            │
│     └──► Signal sim_control to begin                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## ROS Architecture

### ROS Noetic Integration

AirTaxiSim uses ROS Noetic as the middleware for inter-component communication:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              ROS Architecture                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                              ┌───────────────┐                              │
│                              │  ROS Master   │                              │
│                              │  (roscore)    │                              │
│                              └───────┬───────┘                              │
│                                      │                                      │
│        ┌─────────────────────────────┼─────────────────────────────┐        │
│        │                             │                             │        │
│        ▼                             ▼                             ▼        │
│   ┌─────────┐                 ┌─────────────┐                ┌───────────┐  │
│   │Env Node │                 │Percep. Node │                │ Veh. Node │  │
│   └────┬────┘                 └──────┬──────┘                └─────┬─────┘  │
│        │                             │                             │        │
│        │  /camera/image_raw          │                             │        │
│        ├────────────────────────────►│                             │        │
│        │  /lidar/points              │                             │        │
│        ├────────────────────────────►│                             │        │
│        │                             │  /perception/objects        │        │
│        │                             ├────────────────────────────►│        │
│        │                             │  /perception/occupancy      │        │
│        │                             ├────────────────────────────►│        │
│        │                             │                             │        │
│        │                      ┌──────┴──────┐                      │        │
│        │                      │Ground Stn.  │                      │        │
│        │                      └──────┬──────┘                      │        │
│        │                             │  /target/pose               │        │
│        │                             ├────────────────────────────►│        │
│        │                             │                             │        │
│        │  /vehicle/pose              │                             │        │
│        │◄────────────────────────────┼─────────────────────────────┤        │
│        │                             │                             │        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### ROS Topic Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Complete ROS Topic Flow                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ENVIRONMENT                                                                 │
│  ───────────                                                                 │
│  Publishers:                                                                 │
│  • /camera/image_raw      → sensor_msgs/Image                               │
│  • /camera/depth          → sensor_msgs/Image                               │
│  • /lidar/points          → sensor_msgs/PointCloud2                         │
│  • /collision             → std_msgs/Bool                                   │
│  Subscribers:                                                                │
│  • /vehicle/pose          ← geometry_msgs/PoseStamped                       │
│                                                                              │
│  PERCEPTION                                                                  │
│  ──────────                                                                  │
│  Subscribers:                                                                │
│  • /camera/image_raw      → Image processing                                │
│  • /lidar/points          → Point cloud processing                          │
│  Publishers:                                                                 │
│  • /perception/objects    → DetectedObjectArray                             │
│  • /perception/occupancy  → OccupancyGrid3D                                 │
│  • /perception/landing_pad→ geometry_msgs/PoseStamped                       │
│                                                                              │
│  GROUND STATION                                                              │
│  ──────────────                                                              │
│  Publishers:                                                                 │
│  • /target/pose           → geometry_msgs/PoseStamped                       │
│  Subscribers:                                                                │
│  • /vehicle/pose          → Mission monitoring                              │
│  • /mission/status        → Status updates                                  │
│                                                                              │
│  VEHICLE & PLANNING                                                          │
│  ─────────────────                                                          │
│  Subscribers:                                                                │
│  • /target/pose           → Global target                                   │
│  • /perception/objects    → Obstacle information                            │
│  • /perception/occupancy  → 3D occupancy map                                │
│  Publishers:                                                                 │
│  • /vehicle/pose          → Current vehicle pose                            │
│  • /vehicle/state         → Vehicle operational state                       │
│  • /target/waypoint       → Current waypoint                                │
│  • /planner/path          → Planned path                                    │
│                                                                              │
│  SIMULATION CONTROL                                                          │
│  ──────────────────                                                          │
│  Subscribers:                                                                │
│  • /* (all topics)        → Recording                                       │
│  • /vehicle/pose          → Mission monitoring                              │
│  • /collision             → Collision detection                             │
│  Publishers:                                                                 │
│  • /simulation/status     → Simulation state                                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Custom ROS Messages

```
msg/
├── VehicleState.msg          # Vehicle operational state
├── MissionStatus.msg         # Mission progress information
├── DetectedObject.msg        # Single detected object
├── DetectedObjectArray.msg   # Array of detected objects
├── OccupancyGrid3D.msg       # 3D occupancy grid
├── GroundStationStatus.msg   # Ground station status
├── VertipadAssignment.msg    # Landing pad assignment
├── SimulationStatus.msg      # Simulation state
└── SimulationCommand.msg     # Simulation control commands
```

## Complete Simulation Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Complete Simulation Workflow                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 1. INITIALIZATION                                                    │    │
│  │    • Parse configuration (configs/*.yml)                            │    │
│  │    • Start Docker containers (docker-compose up)                    │    │
│  │    • Initialize ROS nodes                                           │    │
│  │    • Load vehicle model (GUAM or MiniHawk)                          │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                      │                                       │
│                                      ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 2. ENVIRONMENT SETUP                                                │    │
│  │    • Load CARLA map                                                 │    │
│  │    • Spawn ego vehicle at initial position                          │    │
│  │    • Spawn adversarial vehicles                                     │    │
│  │    • Configure weather and traffic                                  │    │
│  │    • Attach and configure sensors                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                      │                                       │
│                                      ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 3. MISSION START                                                    │    │
│  │    • Ground station publishes global target (/target/pose)          │    │
│  │    • Simulation control begins monitoring                           │    │
│  │    • Recording starts (if enabled)                                  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                      │                                       │
│                                      ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 4. MAIN SIMULATION LOOP                                             │    │
│  │    ┌──────────────────────────────────────────────────────────────┐ │    │
│  │    │ a. Sensor Data Generation                                     │ │    │
│  │    │    CARLA generates camera/LiDAR data                         │ │    │
│  │    │    Publishes to /camera/*, /lidar/*                          │ │    │
│  │    └──────────────────────────────────────────────────────────────┘ │    │
│  │                                   │                                  │    │
│  │    ┌──────────────────────────────────────────────────────────────┐ │    │
│  │    │ b. Perception Processing                                      │ │    │
│  │    │    • YOLOv5 object detection                                 │ │    │
│  │    │    • Depth clustering                                        │ │    │
│  │    │    • Octomap generation                                      │ │    │
│  │    │    Publishes to /perception/*                                │ │    │
│  │    └──────────────────────────────────────────────────────────────┘ │    │
│  │                                   │                                  │    │
│  │    ┌──────────────────────────────────────────────────────────────┐ │    │
│  │    │ c. Path Planning                                              │ │    │
│  │    │    • Receive occupancy grid                                  │ │    │
│  │    │    • Run A*/RRT planning                                     │ │    │
│  │    │    • Generate waypoints                                      │ │    │
│  │    │    Publishes to /target/waypoint, /planner/path              │ │    │
│  │    └──────────────────────────────────────────────────────────────┘ │    │
│  │                                   │                                  │    │
│  │    ┌──────────────────────────────────────────────────────────────┐ │    │
│  │    │ d. Vehicle Control                                            │ │    │
│  │    │    • Receive waypoints                                       │ │    │
│  │    │    • Run physics simulation                                  │ │    │
│  │    │    • Execute low-level control (400 Hz)                      │ │    │
│  │    │    • Compute new pose                                        │ │    │
│  │    │    Publishes to /vehicle/pose                                │ │    │
│  │    └──────────────────────────────────────────────────────────────┘ │    │
│  │                                   │                                  │    │
│  │    ┌──────────────────────────────────────────────────────────────┐ │    │
│  │    │ e. Environment Update                                         │ │    │
│  │    │    • Receive new pose                                        │ │    │
│  │    │    • Update vehicle position in CARLA (teleport)             │ │    │
│  │    │    • Render new frame                                        │ │    │
│  │    │    → Loop back to (a)                                        │ │    │
│  │    └──────────────────────────────────────────────────────────────┘ │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                      │                                       │
│                       ┌──────────────┴──────────────┐                       │
│                       │                             │                       │
│                       ▼                             ▼                       │
│  ┌─────────────────────────────┐    ┌─────────────────────────────────┐    │
│  │ 5a. SUCCESS                  │    │ 5b. FAILURE                      │    │
│  │     Target reached           │    │     Collision detected           │    │
│  │     Velocity < threshold     │    │     Timeout exceeded             │    │
│  └─────────────────────────────┘    └─────────────────────────────────┘    │
│                       │                             │                       │
│                       └──────────────┬──────────────┘                       │
│                                      ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 6. POST-PROCESSING                                                  │    │
│  │    • Stop recording                                                 │    │
│  │    • Collect final metrics                                          │    │
│  │    • Generate results report                                        │    │
│  │    • Shutdown containers                                            │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Configuration System

### Hierarchical Configuration

```yaml
# Main config: configs/single-static-jaxguam.yml
map: Town02_Opt
spectator_follows_ego_vehicle: false

ego_vehicle:
  reference_topic: /target/pose
  planner_topic: /target/waypoint
  planner:
    type: a_star
    distance_threshold: 1
    speed_threshold: 3
    speed_check_time: 0.5
  include: ego_vehicle/jaxguam.yml    # Vehicle-specific config
  location:
    x: 0
    y: 75
    z: 75
  velocity:
    x: 0
    y: 0
    z: 0

# Included file: configs/ego_vehicle/jaxguam.yml
vehicle_type: jaxguam
physics_engine: jax_guam
control:
  type: pid
  gains:
    kp: [1.0, 1.0, 1.0]
    ki: [0.1, 0.1, 0.1]
    kd: [0.5, 0.5, 0.5]
```

## Running AirTaxiSim

### Basic Usage

```bash
# Clone repository
git clone https://github.com/USC-CATT/airtaxisim.git --recurse-submodules

# Install host dependency
python3 -m pip install loguru

# Run simulation
cd airtaxisim
python3 rraaa.py configs/single-static-jaxguam.yml
```

### Prerequisites

- Ubuntu 20.04.6 LTS or 22.04.4 LTS
- NVIDIA GPU (RTX series recommended)
- Docker and NVIDIA Docker Toolkit
- Python 3.8+

## Component Summary

| Component | Location | Purpose |
|-----------|----------|---------|
| **configs** | `/configs` | YAML scenario definitions |
| **docker** | `/docker` | Container configurations |
| **env_sim** | `/env_sim` | CARLA environment simulation |
| **ground_station** | `/ground_station` | Mission control service |
| **msg** | `/msg` | ROS message definitions |
| **path_planner** | `/path_planner` | A*/RRT path planning |
| **perception** | `/perception` | YOLOv5, depth clustering |
| **sim_control** | `/sim_control` | Simulation monitoring |
| **tests** | `/tests` | Test suites |
| **utils** | `/utils` | Shared utilities |
| **vehicles** | `/vehicles` | GUAM/MiniHawk models |

## Key Design Principles

1. **Modularity**: Docker containers enable component isolation and easy swapping
2. **Configurability**: Hierarchical YAML configuration for scenario definition
3. **Extensibility**: Easy integration of custom algorithms and vehicle models
4. **ROS-based Communication**: Standardized message passing via ROS topics
5. **Minimal Host Dependencies**: Only loguru required on host machine
6. **High Fidelity**: Integration with CARLA for photorealistic simulation

## References

- [AirTaxiSim Research Paper](https://ayooshbansal.com/assets/pdf/AirTaxiSim.pdf)
- [CARLA Simulator](https://carla.org/)
- [ROS Noetic](https://wiki.ros.org/noetic)
- [NASA GUAM Vehicle](https://sacd.larc.nasa.gov/uam-refs/)
- [MiniHawk-VTOL](https://github.com/StephenCarlson/MiniHawk-VTOL)

---

*AirTaxiSim is developed collaboratively for advancing research in autonomous aerial mobility.*
