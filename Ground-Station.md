# AirTaxiSim Ground Station Documentation

## Overview

The `ground_station` folder contains the ground station service implementation. This module represents a physical ground station as a separate containerized service, responsible for mission control, global target setting, and high-level coordination of air taxi operations.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Ground Station Module                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │               Mission Control Interface                   │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │   Target    │  │   Flight    │  │    Mission      │   │  │
│   │  │  Selection  │  │  Clearance  │  │   Monitoring    │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                              │                                   │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │             Communication Interface                       │  │
│   │  ┌─────────────────────────────────────────────────────┐ │  │
│   │  │               ROS Publishers/Subscribers              │ │  │
│   │  └─────────────────────────────────────────────────────┘ │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Core Functions

### 1. Global Target Setting

The ground station sets the global mission target for the ego vehicle:

```
Ground Station                      Vehicle & Planning
      │                                    │
      │  /target/pose                      │
      ├───────────────────────────────────►│
      │  (Global destination)              │
      │                                    │
      │  Mission confirmation              │
      │◄───────────────────────────────────┤
      │                                    │
```

### 2. Vertipad Management

Manages landing pad assignments and availability:

| Function | Description |
|----------|-------------|
| **Pad Assignment** | Assigns available landing pads to incoming vehicles |
| **Availability Tracking** | Monitors pad occupancy status |
| **Queue Management** | Handles multiple vehicle landing requests |

### 3. Mission Monitoring

Tracks mission progress and status:

- Current vehicle position
- Distance to target
- Estimated time of arrival
- Mission phase (takeoff, cruise, approach, landing)

## ROS Interface

### Published Topics

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/target/pose` | geometry_msgs/PoseStamped | Global mission target |
| `/ground_station/status` | custom_msgs/GSStatus | Ground station status |
| `/vertipad/assignment` | custom_msgs/PadAssignment | Landing pad assignment |

### Subscribed Topics

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/vehicle/pose` | geometry_msgs/PoseStamped | Current vehicle position |
| `/mission/status` | custom_msgs/MissionStatus | Mission progress |
| `/vehicle/state` | custom_msgs/VehicleState | Vehicle operational state |

## Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                  Ground Station Workflow                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Initialization                                               │
│     └──► Load configuration from YAML                            │
│     └──► Initialize ROS node                                     │
│     └──► Set up publishers/subscribers                           │
│                                                                  │
│  2. Target Configuration                                         │
│     └──► Read target from configuration                          │
│     └──► Verify target validity                                  │
│     └──► Assign landing pad (if applicable)                      │
│                                                                  │
│  3. Mission Start                                                │
│     └──► Publish global target to /target/pose                   │
│     └──► Begin mission monitoring                                │
│                                                                  │
│  4. Continuous Monitoring                                        │
│     └──► Track vehicle position                                  │
│     └──► Update ETA calculations                                 │
│     └──► Monitor for anomalies                                   │
│                                                                  │
│  5. Mission Completion                                           │
│     └──► Verify target reached                                   │
│     └──► Release landing pad                                     │
│     └──► Report mission success/failure                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Configuration

### Target Configuration

```yaml
# Ground station configuration
ground_station:
  target:
    type: vertipad                    # Options: vertipad, coordinate, waypoint
    vertipad_id: pad_01               # For vertipad type
    position:                         # For coordinate type
      x: 100.0
      y: 200.0
      z: 0.0
    tolerance: 2.0                    # Acceptable distance from target (m)
```

### Communication Settings

```yaml
ground_station:
  ros:
    node_name: ground_station
    publish_rate: 10                  # Hz
    topics:
      target_pose: /target/pose
      status: /ground_station/status
```

## Mission Types

### 1. Vertipad Landing

Standard landing on a designated vertipad:

```yaml
mission:
  type: vertipad_landing
  vertipad_id: pad_01
  approach_altitude: 50.0             # Begin descent at this altitude
  final_approach_speed: 2.0           # m/s
```

### 2. Point-to-Point

Navigation to specific coordinates:

```yaml
mission:
  type: point_to_point
  destination:
    x: 500.0
    y: 300.0
    z: 100.0                          # Cruise altitude
```

### 3. Emergency Landing

Triggered by system failures:

```yaml
mission:
  type: emergency_landing
  criteria:
    - gps_failure
    - vision_failure
    - critical_battery
```

## Ground Station States

```
┌─────────────────────────────────────────────────────────────────┐
│                   State Machine                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────┐                                                    │
│   │  IDLE   │◄─────────────────────────────────────────────┐    │
│   └────┬────┘                                               │    │
│        │ Mission assigned                                   │    │
│        ▼                                                    │    │
│   ┌─────────┐                                               │    │
│   │ ACTIVE  │                                               │    │
│   └────┬────┘                                               │    │
│        │                                                    │    │
│        ├──────────────────────┐                             │    │
│        │                      │                             │    │
│        ▼                      ▼                             │    │
│   ┌─────────┐          ┌──────────┐                         │    │
│   │ SUCCESS │          │ FAILURE  │                         │    │
│   └────┬────┘          └────┬─────┘                         │    │
│        │                    │                               │    │
│        └────────────────────┴───────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Message Definitions

### PoseStamped (Target)

```
# geometry_msgs/PoseStamped
header:
  seq: uint32
  stamp: time
  frame_id: string
pose:
  position:
    x: float64
    y: float64
    z: float64
  orientation:
    x: float64
    y: float64
    z: float64
    w: float64
```

### Custom Mission Status

```
# custom_msgs/MissionStatus
header: Header
mission_id: string
phase: string              # TAKEOFF, CRUISE, APPROACH, LANDING
progress: float32          # 0.0 to 1.0
eta_seconds: float32
distance_to_target: float32
status: string             # IN_PROGRESS, COMPLETED, FAILED
```

## Integration with Other Modules

```
                    Ground Station
                          │
            ┌─────────────┼─────────────┐
            │             │             │
            ▼             ▼             ▼
    ┌───────────┐  ┌───────────┐  ┌───────────┐
    │  Vehicle  │  │   Sim     │  │Environment│
    │  Planning │  │  Control  │  │   Sim     │
    └───────────┘  └───────────┘  └───────────┘
    
    Receives       Reports       Coordinates
    target         mission       vertipad
    position       status        positions
```

## Usage Example

```python
#!/usr/bin/env python3
import rospy
from geometry_msgs.msg import PoseStamped

class GroundStation:
    def __init__(self):
        rospy.init_node('ground_station')
        
        # Publishers
        self.target_pub = rospy.Publisher(
            '/target/pose', 
            PoseStamped, 
            queue_size=10
        )
        
        # Load configuration
        self.target = self.load_target_config()
        
    def publish_target(self):
        msg = PoseStamped()
        msg.header.stamp = rospy.Time.now()
        msg.header.frame_id = "world"
        msg.pose.position.x = self.target['x']
        msg.pose.position.y = self.target['y']
        msg.pose.position.z = self.target['z']
        
        self.target_pub.publish(msg)
        
    def run(self):
        rate = rospy.Rate(10)  # 10 Hz
        while not rospy.is_shutdown():
            self.publish_target()
            rate.sleep()

if __name__ == '__main__':
    gs = GroundStation()
    gs.run()
```

## Future Enhancements

1. **Multi-Vehicle Coordination**: Support for managing multiple air taxis
2. **Dynamic Rerouting**: Real-time mission updates based on conditions
3. **Airspace Integration**: Communication with air traffic management systems
4. **Fleet Management**: Advanced scheduling and dispatching

---

*The ground station module is designed to be extensible for future urban air mobility scenarios.*
