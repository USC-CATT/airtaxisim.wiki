# AirTaxiSim Configs Folder Documentation

## Overview

The `configs` folder contains YAML configuration files that define simulation scenarios and select automation components. These files serve as the primary interface for users to customize and control simulation runs without requiring deep technical expertise.

## Configuration Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                   Configuration Hierarchy                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │              Main Configuration File                      │  │
│   │        (e.g., single-static-jaxguam.yml)                 │  │
│   └─────────────────────┬────────────────────────────────────┘  │
│                         │                                        │
│                         │ include                                │
│                         ▼                                        │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │           Vehicle Configuration                           │  │
│   │         (e.g., ego_vehicle/jaxguam.yml)                  │  │
│   └─────────────────────┬────────────────────────────────────┘  │
│                         │                                        │
│                         │ include                                │
│                         ▼                                        │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │         Component-Specific Configs                        │  │
│   │    (sensors, controllers, planners, etc.)                │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Configuration Categories

### 1. Containerized Services

Define which Docker services to include in a simulation run:

```yaml
services:
  environment: true
  perception: true
  vehicle_planning: true
  ground_station: true
  sim_control: true
```

### 2. Data Flows

Select between different trajectory sources and data pipelines:

```yaml
ego_vehicle:
  reference_topic: /target/pose        # Global target source
  planner_topic: /target/waypoint      # Local waypoint source
```

### 3. Ego Vehicle Configuration

Define the primary vehicle's initial state:

```yaml
ego_vehicle:
  include: ego_vehicle/jaxguam.yml     # Vehicle model selection
  location:
    x: 0                                # Initial X position (meters)
    y: 75                               # Initial Y position (meters)
    z: 75                               # Initial Z position (altitude)
  velocity:
    x: 0                                # Initial X velocity (m/s)
    y: 0                                # Initial Y velocity (m/s)
    z: 0                                # Initial Z velocity (m/s)
```

### 4. Planner Configuration

Select and configure path planning algorithms:

```yaml
planner:
  type: a_star                          # Options: "simple", "a_star", "rrt"
  distance_threshold: 1                 # Distance to consider waypoint reached (m)
  speed_threshold: 3                    # Minimum speed between waypoints (m/s)
  speed_check_time: 0.5                 # Speed verification period (seconds)
```

### 5. Simulation Target

Define mission goals and targets:

```yaml
target:
  type: landing                         # Mission type
  location:
    x: 100
    y: 200
    z: 0                                # Ground level for landing
  tolerance: 2.0                        # Acceptable distance from target (m)
```

### 6. CARLA Environment

Configure the simulation environment:

```yaml
map: Town02_Opt                         # CARLA map selection
spectator_follows_ego_vehicle: false    # Camera behavior
weather:
  cloudiness: 0.0
  precipitation: 0.0
  sun_altitude_angle: 70.0
```

### 7. Traffic Configuration

Set ground and aerial traffic levels:

```yaml
ground_traffic:
  enabled: true
  density: medium                       # Options: low, medium, high
  
aerial_traffic:
  vehicles:
    - type: adversarial
      trajectory_file: recorded_path.bag
      start_position: [x, y, z]
```

### 8. Adversarial Vehicles

Configure other aerial vehicles and obstacles:

```yaml
adversarial_vehicles:
  - name: obstacle_1
    model: quadrotor
    initial_position: [50, 100, 80]
    motion_pattern: circular
    parameters:
      radius: 20
      speed: 5
```

## Example Configuration File

```yaml
# Test scenario: Single vehicle landing on vertipad
# File: configs/single-static-jaxguam.yml

# Environment settings
map: Town02_Opt
spectator_follows_ego_vehicle: false

# Vehicle configuration
ego_vehicle:
  reference_topic: /target/pose
  planner_topic: /target/waypoint
  planner:
    type: a_star
    distance_threshold: 1
    speed_threshold: 3
    speed_check_time: 0.5
  include: ego_vehicle/jaxguam.yml      # Include vehicle-specific config
  debug: false
  location:
    x: 0
    y: 75
    z: 75
  velocity:
    x: 0
    y: 0
    z: 0

# Mission target
target:
  type: vertipad_landing
  vertipad_id: pad_01

# Weather conditions
weather:
  preset: clear_noon

# Ground traffic
traffic:
  enabled: true
  level: medium
```

## Include Mechanism

The hierarchical include mechanism enables modular configuration:

```yaml
# Main config file
include: ego_vehicle/jaxguam.yml        # Includes all GUAM-specific settings

# To switch vehicles, simply change the include:
include: ego_vehicle/minihawk.yml       # Switches to MiniHawk vehicle
```

**Benefits:**
- Reduces configuration file complexity
- Enables rapid vehicle/component switching
- Promotes reusability of common settings
- Improves readability and maintainability

## Configurable Options Summary

| Category | Options |
|----------|---------|
| **Vehicle Model** | GUAM, MiniHawk, Custom |
| **Path Planner** | simple, a_star, rrt |
| **CARLA Maps** | Town01-Town10, Custom |
| **Weather** | Clear, Rain, Fog, Custom |
| **Traffic Level** | None, Low, Medium, High |
| **Sensors** | Camera, LiDAR, Custom |

## Usage

To run a simulation with a specific configuration:

```bash
cd airtaxisim
python3 rraaa.py configs/single-static-jaxguam.yml
```

## Extending Configurations

To create custom scenarios:

1. Copy an existing configuration file as a template
2. Modify parameters as needed
3. Use `include` statements for common settings
4. Validate YAML syntax before running

## Best Practices

1. **Use includes** for vehicle-specific settings
2. **Document custom configs** with comments
3. **Version control** configuration files
4. **Test incrementally** when making changes
5. **Keep defaults** in separate files for reference

---

*For the full list of configurable options, refer to the simulator's documentation.*
