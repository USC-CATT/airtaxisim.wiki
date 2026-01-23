# AirTaxiSim Simulation Control Documentation

## Overview

The `sim_control` folder contains the simulation control service, a core containerized component that coordinates with host scripts to manage simulation execution. This module is responsible for monitoring critical mission metrics, recording simulations, and coordinating the overall simulation lifecycle.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                  Simulation Control Module                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                  Host Scripts Interface                   │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │   Start/    │  │   Status    │  │    Results      │   │  │
│   │  │    Stop     │  │   Reports   │  │  Aggregation    │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                              │                                   │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                Mission Monitoring                         │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │   Target    │  │  Collision  │  │    Metrics      │   │  │
│   │  │  Reached    │  │  Detection  │  │   Collection    │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                              │                                   │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                 Recording System                          │  │
│   │  ┌─────────────────────────────────────────────────────┐ │  │
│   │  │               ROS Bag Recording                      │ │  │
│   │  └─────────────────────────────────────────────────────┘ │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Core Functions

### 1. Mission Monitoring

Monitors critical mission metrics by evaluating ROS topic data:

| Metric | Description | Evaluation |
|--------|-------------|------------|
| **Target Reached** | Vehicle reached destination | Distance to target < threshold |
| **Collision** | Vehicle collided with obstacle | Collision sensor triggered |
| **Time to Completion** | Mission duration | Timestamp difference |
| **Landing Velocity** | Speed at touchdown | Velocity at landing detection |
| **Landing Accuracy** | Position error at landing | Distance from vertipad center |

### 2. Simulation Recording

Records simulation runs as ROS bags for analysis and replay:

```yaml
recording:
  enabled: true
  output_dir: /recordings
  topics:
    - /vehicle/pose
    - /vehicle/state
    - /camera/image_raw
    - /lidar/points
    - /target/pose
    - /perception/objects
  compression: lz4                    # Options: none, lz4, bz2
```

### 3. Host Communication

Coordinates with host scripts through defined protocols:

```
┌─────────────────────────────────────────────────────────────────┐
│               Host Script ←→ Sim Control Communication           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Host Script                          Sim Control Container     │
│       │                                         │                │
│       │  START_SIMULATION                       │                │
│       ├────────────────────────────────────────►│                │
│       │                                         │                │
│       │  SIMULATION_STARTED                     │                │
│       │◄────────────────────────────────────────┤                │
│       │                                         │                │
│       │  STATUS_REQUEST                         │                │
│       ├────────────────────────────────────────►│                │
│       │                                         │                │
│       │  STATUS_RESPONSE (metrics)              │                │
│       │◄────────────────────────────────────────┤                │
│       │                                         │                │
│       │  SIMULATION_COMPLETE                    │                │
│       │◄────────────────────────────────────────┤                │
│       │                                         │                │
│       │  GET_RESULTS                            │                │
│       ├────────────────────────────────────────►│                │
│       │                                         │                │
│       │  RESULTS_DATA                           │                │
│       │◄────────────────────────────────────────┤                │
│       │                                         │                │
└─────────────────────────────────────────────────────────────────┘
```

## ROS Interface

### Subscribed Topics

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/vehicle/pose` | geometry_msgs/PoseStamped | Current vehicle position |
| `/vehicle/state` | VehicleState | Vehicle operational state |
| `/target/pose` | geometry_msgs/PoseStamped | Mission target |
| `/collision` | std_msgs/Bool | Collision detection |
| `/*` | Various | All topics for recording |

### Published Topics

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/simulation/status` | SimulationStatus | Current simulation status |
| `/simulation/metrics` | SimulationMetrics | Collected metrics |

### Services

| Service | Type | Description |
|---------|------|-------------|
| `/simulation/start` | std_srvs/Trigger | Start simulation |
| `/simulation/stop` | std_srvs/Trigger | Stop simulation |
| `/simulation/pause` | std_srvs/Trigger | Pause simulation |
| `/simulation/resume` | std_srvs/Trigger | Resume simulation |

## Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                Simulation Control Workflow                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Initialization                                               │
│     └──► Load configuration                                      │
│     └──► Initialize ROS node                                     │
│     └──► Set up subscribers for all monitored topics            │
│     └──► Establish host communication channel                   │
│                                                                  │
│  2. Pre-Simulation Checks                                        │
│     └──► Verify all required services are running               │
│     └──► Validate configuration parameters                      │
│     └──► Initialize recording if enabled                        │
│                                                                  │
│  3. Simulation Execution                                         │
│     └──► Signal simulation start to all components              │
│     └──► Begin continuous monitoring                            │
│     └──► Record data to rosbag                                  │
│                                                                  │
│  4. Monitoring Loop                                              │
│     └──► Check target reached condition                         │
│     └──► Check collision condition                              │
│     └──► Collect performance metrics                            │
│     └──► Report status to host                                  │
│                                                                  │
│  5. Termination Conditions                                       │
│     └──► Target reached (success)                               │
│     └──► Collision detected (failure)                           │
│     └──► Timeout exceeded (failure)                             │
│     └──► Manual stop (user interrupt)                           │
│                                                                  │
│  6. Post-Processing                                              │
│     └──► Stop recording                                         │
│     └──► Aggregate final metrics                                │
│     └──► Send results to host                                   │
│     └──► Cleanup resources                                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Configuration

### Full Configuration Example

```yaml
# sim_control configuration
sim_control:
  # Monitoring settings
  monitoring:
    rate: 10                          # Hz
    
    # Target reached criteria
    target_reached:
      distance_threshold: 2.0         # meters
      velocity_threshold: 0.5         # m/s (for landing)
      
    # Timeout
    max_simulation_time: 300          # seconds
    
  # Recording settings
  recording:
    enabled: true
    output_dir: /recordings
    filename_prefix: sim_run
    topics:
      - /vehicle/pose
      - /vehicle/state
      - /camera/image_raw
      - /lidar/points
      - /target/pose
      - /perception/objects
      - /planner/path
    compression: lz4
    split_size: 1024                  # MB, 0 for no split
    
  # Host communication
  host_comm:
    socket_path: /tmp/sim_control.sock
    timeout: 30                       # seconds
    
  # Metrics collection
  metrics:
    collect:
      - time_to_completion
      - total_distance
      - max_velocity
      - landing_velocity
      - landing_accuracy
      - collision_count
      - replanning_count
```

## Metrics Collection

### Collected Metrics

```python
class SimulationMetrics:
    # Timing
    start_time: float
    end_time: float
    duration: float
    
    # Position
    total_distance: float
    path_efficiency: float           # straight_line / actual
    
    # Velocity
    max_velocity: float
    avg_velocity: float
    landing_velocity: float
    
    # Landing
    landing_accuracy: float          # distance from target center
    landing_heading_error: float     # radians
    
    # Safety
    collision_occurred: bool
    min_obstacle_distance: float
    
    # Planning
    replanning_count: int
    planning_failures: int
    
    # Status
    mission_success: bool
    failure_reason: str
```

### Metrics Output Format

```json
{
  "simulation_id": "sim_20240115_143022",
  "config_file": "single-static-jaxguam.yml",
  "vehicle_type": "jaxguam",
  "results": {
    "success": true,
    "duration_seconds": 45.3,
    "total_distance_meters": 156.7,
    "max_velocity_ms": 12.4,
    "landing_velocity_ms": 0.3,
    "landing_accuracy_meters": 0.8,
    "collision_occurred": false
  },
  "timestamps": {
    "start": "2024-01-15T14:30:22Z",
    "end": "2024-01-15T14:31:07Z"
  }
}
```

## Target Reached Detection

```
┌─────────────────────────────────────────────────────────────────┐
│                  Target Reached Detection                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Vehicle Pose ────────────────────────────────────┐              │
│       │                                           │              │
│       ▼                                           │              │
│  ┌─────────────────┐                              │              │
│  │ Distance Check  │                              │              │
│  │ d < threshold?  │                              │              │
│  └────────┬────────┘                              │              │
│           │                                       │              │
│      YES  │  NO ──────────────────────────────────┘              │
│           │                                       (continue)     │
│           ▼                                                      │
│  ┌─────────────────┐                                             │
│  │ Velocity Check  │  (for landing missions)                     │
│  │ v < threshold?  │                                             │
│  └────────┬────────┘                                             │
│           │                                                      │
│      YES  │                                                      │
│           ▼                                                      │
│  ┌─────────────────┐                                             │
│  │ Mission Success │                                             │
│  │ Stop Simulation │                                             │
│  └─────────────────┘                                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## ROS Bag Recording

### Recording Controls

```python
#!/usr/bin/env python3
import rospy
import subprocess
import signal

class RosbagRecorder:
    def __init__(self, config):
        self.config = config
        self.process = None
        
    def start_recording(self):
        """Start rosbag recording"""
        cmd = [
            'rosbag', 'record',
            '-o', self.config['output_dir'] + '/' + self.config['filename_prefix'],
            '--lz4' if self.config['compression'] == 'lz4' else '',
        ] + self.config['topics']
        
        self.process = subprocess.Popen(cmd)
        rospy.loginfo("Started rosbag recording")
        
    def stop_recording(self):
        """Stop rosbag recording"""
        if self.process:
            self.process.send_signal(signal.SIGINT)
            self.process.wait()
            rospy.loginfo("Stopped rosbag recording")
```

### Bag Analysis

```bash
# List topics in bag
rosbag info recording.bag

# Extract specific topic
rosbag filter recording.bag filtered.bag "topic == '/vehicle/pose'"

# Play back recording
rosbag play recording.bag
```

## Implementation Example

```python
#!/usr/bin/env python3
import rospy
import numpy as np
from geometry_msgs.msg import PoseStamped
from std_msgs.msg import Bool
from airtaxisim_msgs.msg import SimulationStatus

class SimulationControl:
    def __init__(self):
        rospy.init_node('sim_control')
        
        # Parameters
        self.target_distance_threshold = rospy.get_param('~target_threshold', 2.0)
        self.max_sim_time = rospy.get_param('~max_time', 300)
        
        # State
        self.current_pose = None
        self.target_pose = None
        self.start_time = None
        self.collision_detected = False
        
        # Publishers
        self.status_pub = rospy.Publisher(
            '/simulation/status', 
            SimulationStatus, 
            queue_size=1
        )
        
        # Subscribers
        rospy.Subscriber('/vehicle/pose', PoseStamped, self.pose_callback)
        rospy.Subscriber('/target/pose', PoseStamped, self.target_callback)
        rospy.Subscriber('/collision', Bool, self.collision_callback)
        
    def pose_callback(self, msg):
        self.current_pose = msg.pose
        self.check_target_reached()
        
    def target_callback(self, msg):
        self.target_pose = msg.pose
        
    def collision_callback(self, msg):
        if msg.data:
            self.collision_detected = True
            self.end_simulation(success=False, reason="Collision detected")
            
    def check_target_reached(self):
        if self.current_pose is None or self.target_pose is None:
            return
            
        distance = self.compute_distance(self.current_pose, self.target_pose)
        
        if distance < self.target_distance_threshold:
            self.end_simulation(success=True)
            
    def end_simulation(self, success, reason=""):
        status = SimulationStatus()
        status.status = "COMPLETED" if success else "FAILED"
        status.collision_occurred = self.collision_detected
        self.status_pub.publish(status)
        
        # Signal host
        self.signal_host_completion(success, reason)

if __name__ == '__main__':
    controller = SimulationControl()
    rospy.spin()
```

## Integration with Host Scripts

The simulation control service communicates with host scripts through:

1. **File-based signaling**: Status files written to shared volumes
2. **Socket communication**: For real-time status updates
3. **Exit codes**: Container exit codes indicate success/failure

---

*The simulation control module provides centralized management for simulation execution and data collection.*
