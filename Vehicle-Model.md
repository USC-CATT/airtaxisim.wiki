# AirTaxiSim Vehicles Folder Workflow Documentation

## Overview

The `vehicles` folder in the AirTaxiSim repository contains the vehicle models and physics engines that simulate aerial vehicles within the CARLA-based urban environment. This documentation explains the workflow, architecture, and integration of vehicle components in AirTaxiSim.

## System Architecture

The vehicle model is a core component of AirTaxiSim's modular architecture. It operates as a containerized Docker service that communicates with other simulation components via ROS (Robot Operating System) Noetic.

```
┌─────────────────────────────────────────────────────────────────┐
│                      AirTaxiSim Architecture                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│   │  Environment │    │  Perception  │    │   Ground Station │  │
│   │   (CARLA)    │    │              │    │                  │  │
│   └──────┬───────┘    └──────┬───────┘    └────────┬─────────┘  │
│          │                   │                      │            │
│          │         ROS Topics/Messages              │            │
│          │                   │                      │            │
│   ┌──────▼───────────────────▼──────────────────────▼─────────┐ │
│   │                Vehicle & Planning Module                   │ │
│   │  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐   │ │
│   │  │   Planner   │  │  Controller │  │  Vehicle Physics │   │ │
│   │  │  (A*/RRT)   │  │    (PID/L1) │  │     (GUAM/       │   │ │
│   │  │             │  │             │  │     MiniHawk)    │   │ │
│   │  └─────────────┘  └─────────────┘  └──────────────────┘   │ │
│   └───────────────────────────────────────────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Supported Vehicle Models

AirTaxiSim supports two primary aerial vehicle models:

### 1. GUAM (Generic Urban Air Mobility) Vehicle

The GUAM model is a **life-scale hybrid fixed-wing VTOL** (Vertical Take-Off and Landing) vehicle adapted from NASA Langley Research Center's simulator.

**Key Characteristics:**
- Full-scale air taxi simulation
- Originally developed as a continuous-time Simulink model
- Converted to a time-stepped Python model using JAX for high performance
- Supports real-time execution
- Enables multiple simultaneous vehicle instances

**Source Reference:** [JAX-GUAM Repository](https://github.com/oswinso/jax_guam)

### 2. MiniHawk-VTOL

MiniHawk is a **small tiltrotor aerial vehicle** with VTOL capabilities that utilizes Gazebo simulation.

**Key Characteristics:**
- Small-scale vehicle suitable for sim-to-real validation
- Can be 3D printed and assembled for physical testing
- Provides accessible pathway for autonomous control research
- Uses Gazebo physics simulation

**Source Reference:** [MiniHawk-VTOL Repository](https://github.com/StephenCarlson/MiniHawk-VTOL)

## Vehicle Model Workflow

### 1. Initialization Phase

```
Configuration File → Host Scripts → Vehicle Service Container
```

The workflow begins when the host script parses the configuration file:

```yaml
# Example configuration snippet
ego_vehicle:
  reference_topic: /target/pose
  planner_topic: /target/waypoint
  planner:
    type: a_star
    distance_threshold: 1
    speed_threshold: 3
  include: ego_vehicle/jaxguam.yml  # Vehicle selection
  location:
    x: 0
    y: 75
    z: 75
  velocity:
    x: 0
    y: 0
    z: 0
```

### 2. Vehicle Selection

Switching between vehicle models is straightforward through configuration:

| Configuration | Vehicle |
|---------------|---------|
| `include: ego_vehicle/jaxguam.yml` | NASA GUAM (full-scale) |
| `include: ego_vehicle/minihawk.yml` | MiniHawk-VTOL (small-scale) |

### 3. Physics Simulation Loop

The vehicle model operates in a synchronized loop with CARLA:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Vehicle Simulation Loop                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   1. Receive Reference    ← Path Planner generates waypoints    │
│      Trajectory                                                  │
│                                                                  │
│   2. Compute Vehicle      ← High-fidelity physics engine        │
│      Dynamics               calculates forces/moments           │
│                                                                  │
│   3. Execute Low-Level    ← PID or L1 Adaptive Control          │
│      Control                (runs at ~400 Hz)                   │
│                                                                  │
│   4. Update Vehicle       ← Transform to CARLA coordinate       │
│      Pose                   frame                               │
│                                                                  │
│   5. Synchronize with     ← Pose updates at same/higher         │
│      CARLA                  frequency than CARLA                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 4. CARLA Integration

The ego vehicle in CARLA is defined as an object **without physics or gravity simulation**, allowing the external vehicle model to precisely control behavior:

1. Vehicle model computes pose based on physics equations
2. Pose is transformed into CARLA's coordinate frame
3. Vehicle "teleports" within CARLA to the new pose
4. CARLA renders the vehicle and environment
5. Sensors attached to the vehicle generate data

## Control Architecture

### Low-Level Control Integration

Low-level control is embedded within vehicle models due to:

1. **High-frequency requirements:** Low-level control loops run at ~400 Hz compared to ~10 Hz for other autonomy components
2. **Vehicle-specific tuning:** Control parameters are highly specialized to specific vehicle designs

### Supported Controllers

| Controller Type | Description |
|-----------------|-------------|
| **PID Control** | Proportional-Integral-Derivative controller for basic stability |
| **L1 Adaptive Control** | Advanced adaptive controller for robust performance |

## Path Planning Integration

The vehicle model receives waypoints from the planning module through ROS topics:

```yaml
# Topic configuration
reference_topic: /target/pose      # Global target from ground station
planner_topic: /target/waypoint    # Local waypoints from planner
```

**Supported Planners:**
- **A\* Algorithm:** Grid-based pathfinding with obstacle avoidance
- **RRT (Rapidly-exploring Random Trees):** Sampling-based planning for complex environments

## Data Flow Diagram

```
Ground Station                 Perception                    Environment
     │                             │                              │
     │ Global Target               │ Detected Objects            │ Sensor Data
     │                             │ Occupancy Grid              │
     ▼                             ▼                              │
┌─────────────────────────────────────────────────────────────────┘
│                                                                  
│  ┌──────────────────────────────────────────────────────────┐   
│  │                   Path Planner                            │   
│  │  • A* / RRT algorithm                                     │   
│  │  • Dynamic replanning on obstacle detection               │   
│  │  • Collision-free trajectory generation                   │   
│  └─────────────────────┬────────────────────────────────────┘   
│                        │                                         
│                        ▼ Waypoints                              
│  ┌──────────────────────────────────────────────────────────┐   
│  │                  Vehicle Model                            │   
│  │  • High-fidelity physics simulation                       │   
│  │  • Aerodynamics, propulsion, control                      │   
│  │  • Coordinate transformation                              │   
│  └─────────────────────┬────────────────────────────────────┘   
│                        │                                         
│                        ▼ Pose Commands                          
│  ┌──────────────────────────────────────────────────────────┐   
│  │                    CARLA                                  │   
│  │  • Environment rendering                                  │   
│  │  • Sensor simulation                                      │   
│  │  • Traffic generation                                     │   
│  └──────────────────────────────────────────────────────────┘   
```

## Configuration Parameters

### Vehicle-Specific Configuration

Each vehicle has its own configuration file containing:

```yaml
# Vehicle physics parameters
mass: <vehicle_mass_kg>
inertia: <inertia_tensor>
motor_configuration: <motor_layout>
control_gains: <pid_or_l1_parameters>

# Sensor attachments
sensors:
  - type: camera
    position: [x, y, z]
    orientation: [roll, pitch, yaw]
  - type: lidar
    position: [x, y, z]
    points_per_second: 100000
```

### Planner Configuration

```yaml
planner:
  type: a_star              # or "simple", "rrt"
  distance_threshold: 1     # meters to consider waypoint reached
  speed_threshold: 3        # m/s minimum speed between waypoints
  speed_check_time: 0.5     # seconds for speed verification
```

## Adding Custom Vehicles

AirTaxiSim is designed to be extensible. To add a custom vehicle:

1. **Create Vehicle Model Module**
   - Implement physics equations (aerodynamics, propulsion)
   - Define control interface (input: waypoints, output: pose)

2. **Create Configuration File**
   ```yaml
   # ego_vehicle/custom_vehicle.yml
   vehicle_type: custom
   physics_engine: custom_physics
   # ... vehicle-specific parameters
   ```

3. **Integrate with ROS**
   - Subscribe to waypoint topics
   - Publish pose updates

4. **Add CARLA Asset**
   - Create 3D model for visualization
   - Define sensor attachment points

## Multi-Vehicle Simulation

AirTaxiSim supports multiple aerial vehicles simultaneously:

1. **Pre-recorded Trajectories:** Record vehicle trajectories and replay them as obstacles
2. **Independent Physics Engines:** Each vehicle can have its own physics simulation instance
3. **ROS Namespacing:** Multiple vehicle nodes communicate through namespaced topics

## Future Enhancements

Planned improvements to the vehicles module include:

- **Environmental Interaction:** Wind disturbances and ground effect modeling
- **CARLA 0.10.0 Support:** Unreal Engine 5.5 for improved visual fidelity
- **Scenic Integration:** Support for scenario definition languages

## References

- [AirTaxiSim GitHub Repository](https://github.com/CPS-IL/airtaxisim)
- [NASA GUAM Vehicle Reference](https://sacd.larc.nasa.gov/uam-refs/)
- [JAX-GUAM Implementation](https://github.com/oswinso/jax_guam)
- [MiniHawk-VTOL](https://github.com/StephenCarlson/MiniHawk-VTOL)
- [CARLA Simulator](https://carla.org/)
- [ROS Noetic Documentation](https://wiki.ros.org/noetic)

---

*Documentation generated based on the AirTaxiSim research paper and repository structure. For the latest updates, refer to the official repository documentation.*


