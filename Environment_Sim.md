# AirTaxiSim Environment Simulation (env_sim) Documentation

## Overview

The `env_sim` folder contains the environment simulation components built on a customized version of CARLA. This module provides high-fidelity representation of urban settings with air taxi-specific assets, including landing pads and 3D animation models for aerial vehicles.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                 Environment Simulation Module                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                    CARLA Simulator                        │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │   Physics   │  │  Rendering  │  │    Traffic      │   │  │
│   │  │   Engine    │  │   Engine    │  │   Manager       │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                              │                                   │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │              AirTaxiSim Extensions                        │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │  Vertipads  │  │  Air Taxi   │  │   Aerial        │   │  │
│   │  │   Assets    │  │   Models    │  │   Traffic       │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                              │                                   │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                 Sensor Simulation                         │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │   Camera    │  │    LiDAR    │  │    Other        │   │  │
│   │  │   Sensors   │  │   Sensors   │  │   Sensors       │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. CARLA Integration

The environment service is built on CARLA 0.9.15, providing:

- **Photorealistic Rendering**: High-fidelity urban environments
- **Physics Simulation**: Realistic ground vehicle dynamics
- **Traffic Generation**: Dynamic ground traffic scenarios
- **Weather System**: Configurable weather conditions
- **Sensor Framework**: Comprehensive sensor simulation

### 2. AirTaxiSim Extensions

Custom additions to CARLA for air taxi simulation:

| Extension | Description |
|-----------|-------------|
| **Vertipads** | Landing pad assets for air taxi operations |
| **Air Taxi Models** | 3D models for GUAM and MiniHawk vehicles |
| **Aerial Traffic** | Support for multiple aerial vehicles |
| **Custom Maps** | Urban environments optimized for UAM |

## Environment Service Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                Environment Service Workflow                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Initialize CARLA Server                                      │
│     └──► Load specified map                                      │
│     └──► Configure rendering settings                            │
│                                                                  │
│  2. Spawn Entities                                               │
│     └──► Ego vehicle at specified position                       │
│     └──► Adversarial aerial vehicles                             │
│     └──► Ground traffic vehicles                                 │
│                                                                  │
│  3. Configure Sensors                                            │
│     └──► Attach cameras to ego vehicle                           │
│     └──► Attach LiDAR sensors                                    │
│     └──► Configure sensor parameters                             │
│                                                                  │
│  4. Set Environmental Conditions                                 │
│     └──► Weather settings                                        │
│     └──► Lighting conditions                                     │
│                                                                  │
│  5. Simulation Loop                                              │
│     └──► Receive vehicle pose from physics engine                │
│     └──► Update ego vehicle position (teleport)                  │
│     └──► Generate sensor data                                    │
│     └──► Publish to ROS topics                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Sensor Simulation

### Camera Sensors

```yaml
# Camera configuration example
camera:
  type: rgb
  image_size_x: 1920
  image_size_y: 1080
  fov: 90
  position:
    x: 0.5
    y: 0.0
    z: 0.3
  rotation:
    pitch: -15
    yaw: 0
    roll: 0
```

**Supported Camera Types:**
- RGB Camera
- Depth Camera
- Semantic Segmentation Camera
- Instance Segmentation Camera

### LiDAR Sensors

```yaml
# LiDAR configuration example
lidar:
  channels: 64
  points_per_second: 1200000
  rotation_frequency: 20
  range: 100
  upper_fov: 15
  lower_fov: -25
```

## ROS Topic Publications

The environment service publishes sensor data to ROS topics:

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/camera/image_raw` | sensor_msgs/Image | RGB camera images |
| `/camera/depth` | sensor_msgs/Image | Depth images |
| `/lidar/points` | sensor_msgs/PointCloud2 | LiDAR point clouds |
| `/vehicle/pose` | geometry_msgs/PoseStamped | Vehicle position |
| `/environment/weather` | custom_msgs/Weather | Current weather |

## Vehicle Pose Integration

The ego vehicle in CARLA operates without physics simulation, allowing external vehicle models to control its behavior:

```
External Vehicle Model                    CARLA
       │                                    │
       │  Compute pose from                 │
       │  physics equations                 │
       │                                    │
       ├────────────────────────────────────►
       │  Transform to CARLA                │
       │  coordinate frame                  │
       │                                    │
       │                              ┌─────┴─────┐
       │                              │  Teleport  │
       │                              │  Vehicle   │
       │                              └─────┬─────┘
       │                                    │
       │                              ┌─────┴─────┐
       │                              │  Render   │
       │                              │  Scene    │
       │                              └─────┬─────┘
       │                                    │
       ◄────────────────────────────────────┤
       │       Sensor data                  │
```

## Weather System

Configurable weather parameters:

```yaml
weather:
  cloudiness: 0.0-100.0          # Cloud coverage percentage
  precipitation: 0.0-100.0        # Rain intensity
  precipitation_deposits: 0.0-100.0  # Water puddles
  wind_intensity: 0.0-100.0       # Wind strength
  sun_azimuth_angle: 0.0-360.0    # Sun horizontal position
  sun_altitude_angle: -90.0-90.0  # Sun vertical position
  fog_density: 0.0-100.0          # Fog intensity
  fog_distance: 0.0-inf           # Fog start distance
  wetness: 0.0-100.0              # Surface wetness
```

## Traffic Management

### Ground Traffic

```yaml
traffic:
  ground:
    enabled: true
    vehicles: 50                  # Number of NPC vehicles
    pedestrians: 100              # Number of pedestrians
    behavior: normal              # Options: normal, aggressive, cautious
```

### Aerial Traffic

Support for pre-recorded aerial vehicle trajectories:

```yaml
aerial_traffic:
  - trajectory_file: path1.bag
    vehicle_model: quadrotor
    playback_speed: 1.0
  - trajectory_file: path2.bag
    vehicle_model: air_taxi
    playback_speed: 1.0
```

## Multi-Vehicle Support

AirTaxiSim supports multiple aerial vehicles through trajectory replay:

1. **Record** a vehicle trajectory using rosbag
2. **Replay** the trajectory in subsequent simulation runs
3. **Integrate** the recorded path with the environment

This enables complex multi-agent scenarios without multiple physics engines running simultaneously.

## Available Maps

| Map | Description | Use Case |
|-----|-------------|----------|
| Town01 | Small town | Basic testing |
| Town02 | Small town (variant) | Dense urban |
| Town03 | Large town | Complex scenarios |
| Town02_Opt | Optimized Town02 | Performance testing |
| Custom | User-defined | Specialized scenarios |

## Future Enhancements

### CARLA 0.10.0 Upgrade

Planned upgrade to CARLA 0.10.0 features:

- **Unreal Engine 5.5**: Significantly improved visual fidelity
- **Nanite**: Virtualized geometry for detailed environments
- **Lumen**: Real-time global illumination
- **Enhanced Weather**: More realistic weather effects

## Configuration Example

```yaml
# env_sim configuration
environment:
  carla:
    host: localhost
    port: 2000
    timeout: 30.0
    
  map: Town02_Opt
  
  rendering:
    quality: Epic
    resolution: [1920, 1080]
    
  sensors:
    - type: camera.rgb
      id: front_camera
      # ... camera params
    - type: sensor.lidar.ray_cast
      id: top_lidar
      # ... lidar params
      
  traffic:
    ground_vehicles: 30
    pedestrians: 50
    
  weather:
    preset: clear_noon
```

## API Reference

### Python Interface

```python
# Environment control via CARLA Python API
import carla

# Connect to CARLA server
client = carla.Client('localhost', 2000)
client.set_timeout(30.0)

# Load map
world = client.load_world('Town02_Opt')

# Spawn ego vehicle
spawn_point = carla.Transform(
    carla.Location(x=0, y=75, z=75),
    carla.Rotation(pitch=0, yaw=0, roll=0)
)
vehicle = world.spawn_actor(blueprint, spawn_point)

# Update vehicle pose (teleport)
vehicle.set_transform(new_transform)
```

---

*For CARLA-specific documentation, refer to [CARLA Documentation](https://carla.readthedocs.io/).*
