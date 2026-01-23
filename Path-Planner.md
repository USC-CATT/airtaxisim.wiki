# AirTaxiSim Path Planner Documentation

## Overview

The `path_planner` folder contains path planning algorithms and implementations for autonomous navigation of air taxis. The module generates collision-free trajectories from the current position to the target, supporting dynamic replanning based on updated obstacle information.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Path Planning Module                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Inputs                                                         │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│   │   Current   │  │   Global    │  │     Occupancy Grid      │ │
│   │    Pose     │  │   Target    │  │   (from Perception)     │ │
│   └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘ │
│          │                │                      │               │
│          └────────────────┼──────────────────────┘               │
│                           ▼                                      │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                  Planning Algorithm                       │  │
│   │  ┌─────────┐  ┌─────────────┐  ┌─────────────────────┐   │  │
│   │  │ Simple  │  │    A*       │  │       RRT           │   │  │
│   │  │ Planner │  │  Planner    │  │     Planner         │   │  │
│   │  └─────────┘  └─────────────┘  └─────────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                           │                                      │
│                           ▼                                      │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                  Output: Waypoints                        │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Supported Algorithms

### 1. Simple Planner

Basic direct-line planning for obstacle-free scenarios:

```yaml
planner:
  type: simple
  parameters:
    interpolation_distance: 5.0    # Distance between waypoints (m)
```

**Characteristics:**
- Direct path from current position to target
- No obstacle avoidance
- Useful for testing and baseline comparisons

### 2. A* Planner

Grid-based pathfinding with obstacle avoidance:

```yaml
planner:
  type: a_star
  parameters:
    grid_resolution: 1.0           # Grid cell size (m)
    heuristic: euclidean           # Options: euclidean, manhattan
    diagonal_movement: true
    safety_margin: 2.0             # Buffer around obstacles (m)
```

**Algorithm Flow:**

```
┌─────────────────────────────────────────────────────────────────┐
│                     A* Algorithm Flow                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Discretize space into 3D grid                               │
│     └──► Convert occupancy grid to graph                        │
│                                                                  │
│  2. Initialize open and closed sets                             │
│     └──► Add start node to open set                             │
│                                                                  │
│  3. Main loop:                                                  │
│     └──► Select node with lowest f(n) = g(n) + h(n)            │
│     └──► If goal reached, reconstruct path                      │
│     └──► Expand neighbors, update costs                         │
│     └──► Repeat until goal found or open set empty              │
│                                                                  │
│  4. Smooth path                                                 │
│     └──► Remove unnecessary waypoints                           │
│     └──► Apply path smoothing                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 3. RRT (Rapidly-exploring Random Trees)

Sampling-based planning for complex environments:

```yaml
planner:
  type: rrt
  parameters:
    max_iterations: 5000
    step_size: 5.0                 # Maximum extension distance (m)
    goal_bias: 0.1                 # Probability of sampling goal
    goal_tolerance: 2.0            # Distance to consider goal reached
```

**Algorithm Flow:**

```
┌─────────────────────────────────────────────────────────────────┐
│                     RRT Algorithm Flow                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Initialize tree with start node                             │
│                                                                  │
│  2. Sample random point (with goal bias)                        │
│                                                                  │
│  3. Find nearest node in tree                                   │
│                                                                  │
│  4. Extend towards sample                                       │
│     └──► Check for collisions                                   │
│     └──► Add new node if collision-free                         │
│                                                                  │
│  5. Check if goal reachable from new node                       │
│                                                                  │
│  6. Repeat until goal reached or max iterations                 │
│                                                                  │
│  7. Extract path from tree                                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## ROS Interface

### Subscribed Topics

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/vehicle/pose` | geometry_msgs/PoseStamped | Current vehicle position |
| `/target/pose` | geometry_msgs/PoseStamped | Global mission target |
| `/perception/occupancy` | OccupancyGrid3D | 3D obstacle map |
| `/perception/objects` | DetectedObjectArray | Detected obstacles |

### Published Topics

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/target/waypoint` | geometry_msgs/PoseStamped | Current waypoint |
| `/planner/path` | nav_msgs/Path | Complete planned path |
| `/planner/status` | custom_msgs/PlannerStatus | Planning status |

## Dynamic Replanning

The planner supports dynamic replanning when obstacles are detected:

```
┌─────────────────────────────────────────────────────────────────┐
│                  Dynamic Replanning                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Current Path                    Updated Occupancy               │
│       │                               │                          │
│       └───────────────┬───────────────┘                          │
│                       ▼                                          │
│              ┌────────────────┐                                  │
│              │ Collision Check │                                  │
│              └────────┬───────┘                                  │
│                       │                                          │
│         ┌─────────────┴─────────────┐                            │
│         │                           │                            │
│    No Collision              Collision Detected                  │
│         │                           │                            │
│         ▼                           ▼                            │
│    Continue on              Trigger Replanning                   │
│    Current Path                     │                            │
│                                     ▼                            │
│                              Generate New Path                   │
│                                     │                            │
│                                     ▼                            │
│                              Publish New Waypoints               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Configuration

### Full Configuration Example

```yaml
# path_planner configuration
path_planner:
  # Algorithm selection
  type: a_star                     # Options: simple, a_star, rrt
  
  # Common parameters
  distance_threshold: 1.0          # Distance to consider waypoint reached (m)
  speed_threshold: 3.0             # Minimum speed between waypoints (m/s)
  speed_check_time: 0.5            # Time to verify speed (s)
  
  # A* specific parameters
  a_star:
    grid_resolution: 1.0
    heuristic: euclidean
    diagonal_movement: true
    safety_margin: 2.0
    max_planning_time: 5.0         # Timeout (s)
    
  # RRT specific parameters
  rrt:
    max_iterations: 5000
    step_size: 5.0
    goal_bias: 0.1
    goal_tolerance: 2.0
    smooth_path: true
    
  # Replanning
  replanning:
    enabled: true
    check_frequency: 2.0           # Hz
    replan_threshold: 0.5          # Obstacle distance triggering replan
```

## Octomap Integration

For 3D path planning, the planner integrates with octomap:

```
┌─────────────────────────────────────────────────────────────────┐
│                 Octomap-based Planning                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   LiDAR Point Cloud                                              │
│         │                                                        │
│         ▼                                                        │
│   ┌───────────────┐                                              │
│   │  Point Cloud  │                                              │
│   │    Merger     │  ◄── Multiple LiDAR sources                 │
│   └───────┬───────┘                                              │
│           │                                                      │
│           ▼                                                      │
│   ┌───────────────┐                                              │
│   │    Octomap    │                                              │
│   │   Generator   │  ◄── 3D occupancy grid                      │
│   └───────┬───────┘                                              │
│           │                                                      │
│           ▼                                                      │
│   ┌───────────────┐                                              │
│   │  RRT/A*       │                                              │
│   │   Planner     │  ◄── Collision-free path                    │
│   └───────────────┘                                              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Implementation Example

### Python A* Implementation

```python
#!/usr/bin/env python3
import rospy
import numpy as np
from heapq import heappush, heappop
from geometry_msgs.msg import PoseStamped
from nav_msgs.msg import Path

class AStarPlanner:
    def __init__(self):
        rospy.init_node('a_star_planner')
        
        # Parameters
        self.grid_resolution = rospy.get_param('~grid_resolution', 1.0)
        self.safety_margin = rospy.get_param('~safety_margin', 2.0)
        
        # Publishers
        self.path_pub = rospy.Publisher('/planner/path', Path, queue_size=1)
        self.waypoint_pub = rospy.Publisher('/target/waypoint', PoseStamped, queue_size=1)
        
        # Subscribers
        rospy.Subscriber('/vehicle/pose', PoseStamped, self.pose_callback)
        rospy.Subscriber('/target/pose', PoseStamped, self.target_callback)
        rospy.Subscriber('/perception/occupancy', OccupancyGrid3D, self.occupancy_callback)
        
    def plan(self, start, goal, occupancy_grid):
        """A* planning algorithm"""
        open_set = []
        heappush(open_set, (0, start))
        came_from = {}
        g_score = {start: 0}
        f_score = {start: self.heuristic(start, goal)}
        
        while open_set:
            current = heappop(open_set)[1]
            
            if self.distance(current, goal) < self.grid_resolution:
                return self.reconstruct_path(came_from, current)
            
            for neighbor in self.get_neighbors(current, occupancy_grid):
                tentative_g = g_score[current] + self.distance(current, neighbor)
                
                if neighbor not in g_score or tentative_g < g_score[neighbor]:
                    came_from[neighbor] = current
                    g_score[neighbor] = tentative_g
                    f_score[neighbor] = tentative_g + self.heuristic(neighbor, goal)
                    heappush(open_set, (f_score[neighbor], neighbor))
        
        return None  # No path found
        
    def heuristic(self, a, b):
        """Euclidean distance heuristic"""
        return np.sqrt(sum((ai - bi)**2 for ai, bi in zip(a, b)))
```

## Waypoint Following

The vehicle controller follows waypoints with these parameters:

```yaml
waypoint_following:
  distance_threshold: 1.0          # Switch to next waypoint when within this distance
  speed_threshold: 3.0             # Minimum speed required
  speed_check_time: 0.5            # Time to maintain speed
  lookahead_distance: 10.0         # Pure pursuit lookahead
```

## Performance Metrics

| Metric | Description |
|--------|-------------|
| Planning Time | Time to generate path |
| Path Length | Total distance of planned path |
| Path Smoothness | Curvature statistics |
| Replanning Count | Number of replanning events |
| Success Rate | Percentage of successful plans |

## Future Enhancements

1. **Motion Primitives**: Pre-computed dynamically feasible maneuvers
2. **Model Predictive Control**: Integrated planning and control
3. **Multi-Agent Planning**: Coordination between multiple air taxis
4. **Learning-based Planning**: Neural network path planners

---

*The path planner module is designed to be modular, allowing easy integration of custom planning algorithms.*
