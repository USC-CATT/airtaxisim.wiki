# AirTaxiSim MSG Folder Documentation

## Overview

The `msg` folder contains custom ROS message definitions used for communication between AirTaxiSim's modular components. These messages define the data structures exchanged over ROS topics, enabling standardized communication across Docker containers.

## ROS Message Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                 ROS Message Communication                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐     Custom Messages      ┌─────────────────┐   │
│  │   Sender    │ ─────────────────────►   │    Receiver     │   │
│  │   Node      │     /topic_name          │      Node       │   │
│  └─────────────┘                          └─────────────────┘   │
│                                                                  │
│  Message Types:                                                  │
│  • Standard ROS messages (geometry_msgs, sensor_msgs, etc.)     │
│  • Custom AirTaxiSim messages (defined in msg/)                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Message Categories

### 1. Vehicle State Messages

Messages related to vehicle status and control:

#### VehicleState.msg
```
# Vehicle operational state
Header header

# Position and orientation
geometry_msgs/Pose pose

# Velocities
geometry_msgs/Twist velocity

# Acceleration
geometry_msgs/Accel acceleration

# Vehicle mode
string mode                    # TAKEOFF, CRUISE, LANDING, HOVER, EMERGENCY

# Battery status
float32 battery_percentage
float32 battery_voltage

# System health
bool gps_healthy
bool imu_healthy
bool motors_healthy
```

#### VehicleCommand.msg
```
# Command to vehicle controller
Header header

# Target pose
geometry_msgs/Pose target_pose

# Velocity constraints
float32 max_velocity
float32 max_acceleration

# Command type
string command_type            # GOTO, HOVER, LAND, TAKEOFF

# Priority
uint8 priority                 # 0-255, higher = more urgent
```

### 2. Mission Messages

Messages for mission control and status:

#### MissionStatus.msg
```
# Mission progress information
Header header

# Mission identification
string mission_id
string mission_type            # POINT_TO_POINT, VERTIPAD_LANDING, EMERGENCY

# Progress tracking
string phase                   # TAKEOFF, CRUISE, APPROACH, LANDING
float32 progress               # 0.0 to 1.0
float32 distance_to_target     # meters
float32 eta_seconds            # estimated time of arrival

# Status
string status                  # IN_PROGRESS, COMPLETED, FAILED, ABORTED
string failure_reason          # If status == FAILED
```

#### MissionTarget.msg
```
# Mission target definition
Header header

# Target type
string target_type             # COORDINATE, VERTIPAD, WAYPOINT

# For COORDINATE type
geometry_msgs/Point position

# For VERTIPAD type
string vertipad_id
geometry_msgs/Point vertipad_position

# Tolerances
float32 position_tolerance     # meters
float32 heading_tolerance      # radians
```

### 3. Perception Messages

Messages for perception pipeline output:

#### DetectedObject.msg
```
# Single detected object
Header header

# Object identification
uint32 id
string class_name              # BUILDING, VEHICLE, PEDESTRIAN, DRONE, etc.
float32 confidence             # 0.0 to 1.0

# Bounding box (3D)
geometry_msgs/Point center
geometry_msgs/Vector3 dimensions    # width, height, depth

# Velocity (if tracked)
geometry_msgs/Vector3 velocity
bool velocity_valid
```

#### DetectedObjectArray.msg
```
# Array of detected objects
Header header
DetectedObject[] objects
```

#### OccupancyGrid3D.msg
```
# 3D occupancy grid for path planning
Header header

# Grid parameters
geometry_msgs/Point origin
float32 resolution             # meters per cell
uint32 width                   # cells in x
uint32 height                  # cells in y
uint32 depth                   # cells in z

# Occupancy data (0-100, -1 for unknown)
int8[] data
```

### 4. Sensor Messages

Custom sensor data messages:

#### LidarProcessed.msg
```
# Processed LiDAR data
Header header

# Raw point cloud reference
sensor_msgs/PointCloud2 raw_points

# Segmented clusters
DetectedObject[] clusters

# Ground plane
geometry_msgs/Point ground_normal
float32 ground_distance
```

### 5. Ground Station Messages

Messages for ground station communication:

#### GroundStationStatus.msg
```
# Ground station operational status
Header header

# Station identification
string station_id
string station_name

# Status
string status                  # OPERATIONAL, MAINTENANCE, OFFLINE

# Vertipad availability
string[] available_vertipads
string[] occupied_vertipads

# Weather conditions at station
float32 wind_speed
float32 wind_direction
string weather_condition       # CLEAR, RAIN, FOG, etc.
```

#### VertipadAssignment.msg
```
# Vertipad assignment message
Header header

# Vehicle identification
string vehicle_id

# Assigned vertipad
string vertipad_id
geometry_msgs/Pose vertipad_pose

# Assignment details
time assignment_time
time expected_arrival
time reservation_expiry
```

### 6. Simulation Control Messages

Messages for simulation management:

#### SimulationStatus.msg
```
# Simulation state information
Header header

# Simulation time
float64 sim_time
float64 real_time
float32 time_factor            # sim_time / real_time

# Status
string status                  # RUNNING, PAUSED, STOPPED

# Metrics
bool collision_occurred
float32 total_distance
float32 max_velocity_achieved
```

#### SimulationCommand.msg
```
# Control simulation execution
Header header

# Command
string command                 # START, PAUSE, RESUME, STOP, RESET

# Parameters
float32 time_factor            # For speed control
bool record_rosbag
string recording_path
```

## Message File Structure

```
msg/
├── vehicle/
│   ├── VehicleState.msg
│   ├── VehicleCommand.msg
│   └── VehicleHealth.msg
├── mission/
│   ├── MissionStatus.msg
│   ├── MissionTarget.msg
│   └── MissionWaypoints.msg
├── perception/
│   ├── DetectedObject.msg
│   ├── DetectedObjectArray.msg
│   └── OccupancyGrid3D.msg
├── ground_station/
│   ├── GroundStationStatus.msg
│   └── VertipadAssignment.msg
└── simulation/
    ├── SimulationStatus.msg
    └── SimulationCommand.msg
```

## CMakeLists.txt Configuration

```cmake
find_package(catkin REQUIRED COMPONENTS
  message_generation
  std_msgs
  geometry_msgs
  sensor_msgs
)

add_message_files(
  FILES
  VehicleState.msg
  MissionStatus.msg
  DetectedObject.msg
  DetectedObjectArray.msg
  # ... other messages
)

generate_messages(
  DEPENDENCIES
  std_msgs
  geometry_msgs
  sensor_msgs
)

catkin_package(
  CATKIN_DEPENDS message_runtime std_msgs geometry_msgs sensor_msgs
)
```

## Package.xml Configuration

```xml
<?xml version="1.0"?>
<package format="2">
  <name>airtaxisim_msgs</name>
  <version>1.0.0</version>
  <description>Custom ROS messages for AirTaxiSim</description>
  
  <buildtool_depend>catkin</buildtool_depend>
  
  <build_depend>message_generation</build_depend>
  <build_depend>std_msgs</build_depend>
  <build_depend>geometry_msgs</build_depend>
  <build_depend>sensor_msgs</build_depend>
  
  <exec_depend>message_runtime</exec_depend>
  <exec_depend>std_msgs</exec_depend>
  <exec_depend>geometry_msgs</exec_depend>
  <exec_depend>sensor_msgs</exec_depend>
</package>
```

## Usage Examples

### Python

```python
#!/usr/bin/env python3
import rospy
from airtaxisim_msgs.msg import VehicleState, MissionStatus

def vehicle_state_callback(msg):
    rospy.loginfo(f"Vehicle mode: {msg.mode}")
    rospy.loginfo(f"Position: ({msg.pose.position.x}, {msg.pose.position.y}, {msg.pose.position.z})")

def publish_mission_status():
    pub = rospy.Publisher('/mission/status', MissionStatus, queue_size=10)
    
    msg = MissionStatus()
    msg.header.stamp = rospy.Time.now()
    msg.mission_id = "mission_001"
    msg.phase = "CRUISE"
    msg.progress = 0.5
    msg.status = "IN_PROGRESS"
    
    pub.publish(msg)

if __name__ == '__main__':
    rospy.init_node('example_node')
    rospy.Subscriber('/vehicle/state', VehicleState, vehicle_state_callback)
    publish_mission_status()
    rospy.spin()
```

### C++

```cpp
#include <ros/ros.h>
#include <airtaxisim_msgs/VehicleState.h>
#include <airtaxisim_msgs/MissionStatus.h>

void vehicleStateCallback(const airtaxisim_msgs::VehicleState::ConstPtr& msg) {
    ROS_INFO("Vehicle mode: %s", msg->mode.c_str());
    ROS_INFO("Position: (%.2f, %.2f, %.2f)", 
             msg->pose.position.x, 
             msg->pose.position.y, 
             msg->pose.position.z);
}

int main(int argc, char** argv) {
    ros::init(argc, argv, "example_node");
    ros::NodeHandle nh;
    
    ros::Subscriber sub = nh.subscribe("/vehicle/state", 10, vehicleStateCallback);
    
    ros::spin();
    return 0;
}
```

## Standard ROS Messages Used

In addition to custom messages, AirTaxiSim uses standard ROS messages:

| Package | Message | Usage |
|---------|---------|-------|
| `geometry_msgs` | Pose, PoseStamped | Position/orientation |
| `geometry_msgs` | Twist | Velocity |
| `geometry_msgs` | Accel | Acceleration |
| `sensor_msgs` | Image | Camera data |
| `sensor_msgs` | PointCloud2 | LiDAR data |
| `std_msgs` | Header | Timestamps, frame IDs |
| `nav_msgs` | Path | Waypoint sequences |

## Topic Naming Convention

```
/airtaxisim/
├── vehicle/
│   ├── state              # VehicleState
│   ├── command            # VehicleCommand
│   └── health             # VehicleHealth
├── mission/
│   ├── target             # MissionTarget
│   └── status             # MissionStatus
├── perception/
│   ├── objects            # DetectedObjectArray
│   └── occupancy          # OccupancyGrid3D
├── ground_station/
│   ├── status             # GroundStationStatus
│   └── assignment         # VertipadAssignment
└── simulation/
    ├── status             # SimulationStatus
    └── command            # SimulationCommand
```

---

*Custom messages enable type-safe, standardized communication between AirTaxiSim's modular components.*
