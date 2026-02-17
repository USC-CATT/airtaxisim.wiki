## 1. Scope and Purpose

The `path_planner/` module provides **planning-side ROS nodes** that produce **waypoints** for the vehicle execution layer (e.g., `vehicles/jaxguam`, `vehicles/minihawk`).

**Important reality of this codebase:** the repository contains **multiple independent waypoint generators** that share the *same output topic* (typically `/target/waypoint`). Which planner is “the one in use” is decided by the **scenario config** (the `services:` list loaded by `rraaa.py`).

```
┌─────────────────────────────────────────────────────────────────┐
│                 Path Planning Module                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐   │
│   │                  Path Planner Node(s)                      │  │
│   │                                                          │  │
│   │  ┌─────────────┐   ┌──────────────┐   ┌───────────────┐  │  │
│   │  │  Pose Sub   │   │ Goal Input    │   │ Obstacles     │  │  │
│   │  │ /<type>/pose│   │ /display_node │   │ - static JSON │  │  │
│   │  └─────────────┘   │ /target_pos   │   │ - octomap pts │  │  │
│   │                    └──────────────┘   └───────────────┘  │  │
│   │             │                 │                 │         │  │
│   │             └───────┬─────────┴─────────┬───────┘         │  │
│   │                     ▼                   ▼                 │  │
│   │              ┌───────────────────────────────────────┐    │  │
│   │              │ Planner algorithm                      │    │  │
│   │              │  - Simple / A*  (node_planner.py)       │    │  │
│   │              │  - RRT         (rrt_planner_node.py)    │    │  │
│   │              └───────────────────────────────────────┘    │  │
│   │                               │                            │  │
│   │                               ▼                            │  │
│   │                ┌──────────────────────────────────────┐    │  │
│   │                │ Publish next waypoint                 │    │  │
│   │                │ /target/waypoint (Float32MultiArray)  │    │  │
│   │                └──────────────────────────────────────┘    │  │
│   │                               │                            │  │
│   │                               ▼                            │  │
│   │                ┌──────────────────────────────────────┐    │  │
│   │                │ Optional visualization                │    │  │
│   │                │ /path_planner/map_image (sensor/Image)│    │  │
│   │                └──────────────────────────────────────┘    │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Planner (Waypoint Publisher Semantics)

- Compute or update a list of `waypoints = [[x,y,z], ...]`
- Publish the **current** waypoint to a ROS topic at a fixed rate (10 Hz)
- Advance `waypoint_counter` when the vehicle pose is close enough, or when the vehicle appears “stuck”

### Output Contract: `/target/waypoint`

Both planners publish the same message type:

- Topic: `/target/waypoint`
- Type: `std_msgs/Float32MultiArray`
- Payload convention: `[x, y, z, vx, vy, vz]` (length = 6)

In the current implementations, the publisher typically sends **zero velocities** and uses only the position components.

> **Warning (common failure mode)**
> If you launch two planner nodes at the same time, they can *both publish* to `/target/waypoint`, and the vehicle will “chatter” between competing targets. Always ensure **only one** planner is active for a given `planner_topic`.

---

## 3. Runtime Selection: Planner check (in `single-static-jaxguam.yml`)

- `services/path_planner`
- `services/rrt_planner`

Currently, the **RRT planner** (`trajectory_planner/rrt_planner`) is the planner actually used to drive `/target/waypoint` in that scenario.

Also note:

- `ego_vehicle.planner.type: a_star` exists in the YAML, but the **RRT planner does not use** that field; it only consumes the waypoint-switching parameters (`distance_threshold`, `speed_threshold`, `speed_check_time`).

---

## 4. Directory Structure

```
path_planner/
├── planner/
│ ├── Dockerfile
│ ├── package.xml
│ ├── CMakeLists.txt
│ └── script/
│     └── node_planner.py
│
└── trajectory_planner/ 
  ├── Dockerfile 
  └── rrt_planner/ 
      ├── package.xml 
      ├── CMakeLists.txt 
      └── script/ 
          └── rrt_planner_node.py
`````

`PathPlanner` is in/utils (imported as `utils.planner.PathPlanner`).

---

## 5. PathPlanner + SafePathPlanner

### 5.1 Entry Point: `planner/script/node_planner.py`

- Thin wrapper: instantiates `utils.planner.PathPlanner` and calls `run()`.
- All substantial logic lives in `utils.planner`.

### 5.2 PathPlanner (`planner.py`): Behavior Summary

**Node name**
- `rospy.init_node("planner")`

**Topics**
- Publishes: `/target/waypoint` (`Float32MultiArray`)
- Subscribes: `/{ego_vehicle.type}/pose` (`PoseStamped`) for waypoint progression
- Subscribes: `config['ego_vehicle']['reference_topic']` (`Twist`) but the callback is currently `pass` → **no dynamic goal update**

**Startup path generation**
- The planner computes the full waypoint list once at startup: 
- Start point from `config['ego_vehicle']['location']` 
- Goal point from `config['target']` (supports `absolute` and `relative`)

**Planner modes (`ego_vehicle.planner.type`)**
- `simple`: waypoints = `[goal]` (single-point plan)
- `a_star`: runs a **3D grid A\*** search using a *static obstacle file*: 
- Loads `/catkin_ws/src/planner/script/utils/tmp/static_obstacles.json` 
- Converts obstacle bounding boxes into blocked grid cells (integer lattice) 
- Runs `find_path_3d(start, goal, obstacles=...)` 
- Computes per-segment velocities (but velocities are not published in `/target/waypoint` currently)

**Publishing loop**
- Rate: 10 Hz
- First ~5 seconds: publishes the **initial vehicle location** as a warm-up/hold
- Default publish payload: `[x, y, z, 0, 0, 0]`

**Waypoint advancement**
- If distance to current waypoint < `distance_threshold`: increment counter
- If average speed over `speed_check_time` < `speed_threshold`: treat as “stuck” and increment counter

### 5.3 SafePathPlanner (`planner.py`): Optional Safety Gate

`SafePathPlanner` extends `PathPlanner` with additional verification and safety behaviors:

- Publishes: `/safety/status` (`std_msgs/String`, latched)
- Subscribes to additional safety-related topics (velocity, attitude rates, battery, GPS, wind, obstacles, etc.)
- Uses an MLN-based verifier (`MLNSafetyVerifier`) and can modify waypoint behavior based on verification output

> This safety layer is *not* integrated with the RRT planner node (it wraps the `PathPlanner` implementation).

## 6. What This Module Provides vs. Does Not Provide

### Provided (Verified)
- A waypoint publisher node that can operate in either:
  - **Static** mode (`PathPlanner` with `simple` or `a_star`), or
  - **Online** mode (RRT replanning triggered by OctoMap occupied voxels)
- A shared output contract for vehicles: `/target/waypoint` (6-float array)

### Not Provided (Verified / Practical)
- A single unified “planner framework” that abstracts A* / RRT behind one interface
- A time-parameterized trajectory interface (timestamps, acceleration/jerk constraints, etc.)
- A real dynamic-goal planner (both planners subscribe to `reference_topic`, but callbacks are currently no-op)
- Robust continuous collision checking for RRT edges (segment collision)
- Map generation itself (OctoMap/mapper is handled elsewhere; RRT consumes the result)

---

## 7. Developer Guidance (Actionable)

### 7.1 How to switch planners safely
- In the scenario YAML `services:` list:
  - Enable **either** `path_planner` **or** `rrt_planner`
  - Disable the other
- Verify at runtime:
  - `rostopic info /target/waypoint` → exactly one publisher

### 7.2 If you want “dynamic goal updates”
- Implement `global_target_callback()` in whichever planner you use
- Update `self.goal` (and reset plan state) safely:
  - Use a lock or swap an atomic “plan” structure
  - Avoid modifying `self.path` / `self.waypoints` while publishing without protection

### 7.3 If you want higher-fidelity collision avoidance
- For RRT:
  - Add **edge/segment collision checks** (sample points along the edge and query KDTree)
  - Consider reducing `step_size` or using adaptive stepping

### 7.4 If you rely on A* mode
- Ensure the static obstacle file exists in the container:
  - `/catkin_ws/src/planner/script/utils/tmp/static_obstacles.json`
- Decide how it is generated (e.g., via optional “static obstacle recording” feature) and document that pipeline in the deployment docs.

---

## 8. Quick Checklist for Debugging

1. Who is publishing `/target/waypoint`?
   - `rostopic info /target/waypoint`
2. Does the vehicle pose topic exist?
   - `rostopic echo /<vehicle_type>/pose -n 1`
3. If using RRT, is OctoMap producing occupied voxel centers?
   - `rostopic hz /octomap_point_cloud_centers`
4. If using A*, does `static_obstacles.json` exist inside the planner container?
   - `docker exec -it <path_planner_container> ls -la /catkin_ws/src/planner/script/utils/tmp/`
