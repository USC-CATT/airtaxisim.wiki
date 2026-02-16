- `env_sim` (CARLA↔ROS bridge + vendored `octomap_server` + converter)
- `services/env_sim.yml` (launches `rraaa/run.launch` + host X11 setup)
- `services/mapper.yml` + `mapper.zip` (launches `mapper/mapper.launch`: Multi-LiDAR merge → `octomap_server_node`)
  - Vehicle↔Environment is **pose-injection** (`/{vehicle_type}/pose` → `set_transform()`)
  - In `single-static-jaxguam.yml`, the active planner is `rrt_planner` which consumes `/octomap_point_cloud_centers`

---

## 1. `env_sim/` 

`env_sim/` is the **environment-side simulator interface**. It:
- Connects to CARLA (0.9.15 wheel in this repo) and steps the world
- Spawns/manages sensors and traffic
- Publishes sensors (cameras + LiDAR point clouds) to ROS
- Publishes TF (`map`, `vehicle`, `sensor`) and compact state arrays used by the UI
- Vendors `octomap_server` and a converter tool (but does **not** necessarily launch mapping)

`env_sim/` does **not**:
- Simulate ego vehicle dynamics (done in `vehicles/`, e.g., `vehicles/jaxguam`)
- Select planners or prevent multiple planners publishing `/target/waypoint`
- Implement a global lock-step/barrier across *all* services


```
┌─────────────────────────────────────────────────────────────────┐
│               Environment Simulation Architecture                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌───────────────┐      ┌──────────────────────────────┐        │
│   │ CARLA Server   │      │ Environment Service Node     │        │
│   │ (Docker)       │      │ (node_carla.py)              │        │
│   └───────────────┘      └──────────────────────────────┘        │
│           │                     │                                 │
│           │ CARLA Python API     │ ROS Topics                      │
│           ▼                     ▼                                 │
│   ┌───────────────┐      ┌──────────────────────────────┐        │
│   │  Simulated     │      │  Sensor Data Publisher       │        │
│   │  World State   │      │  (camera/lidar)              │        │
│   └───────────────┘      └──────────────────────────────┘        │
│                                                                  │
│   ┌──────────────────────────────┐                              │
│   │ Input Display / Target Input  │                              │
│   │ (node_input_display.py)       │                              │
│   └──────────────────────────────┘                              │
└─────────────────────────────────────────────────────────────────┘
```


---

## 2. Directory Structure


```
env_sim/
├── Dockerfile
├── carla-0.9.15-cp38-cp38-linux_x86_64.whl
├── octomap_server/                  # vendored ROS octomap_server package
└── rraaa/                           # CARLA↔ROS bridge package + helper nodes
    ├── launch/
    │   ├── run.launch
    │   └── run_backup.launch
    ├── script/
    │   ├── node_carla.py
    │   ├── node_input_display.py
    │   ├── node_vehicle.py
    │   ├── node_2d_pathplanning.py
    │   ├── node_3d_pathplanning.py
    │   └── tools/environment.py
    └── src/convert.cpp              # /octomap_full → /octomap_conv_array
```

---

## 3. How `env_sim` Launched (from `services/env_sim.yml`)

`services/env_sim.yml` launches:

- ROS workspace: `/catkin_ws`
- ROS package: `rraaa`
- Launch file: `run.launch`
- `host_setup`: runs `xhost -local:` and `xhost +local:` (X11 access for GUI nodes)
- A `weather:` block exists in the YAML, but code does not reference any weather parameters** (no `weather_flag`, `lighting_flag`, etc.).

- **`run.launch` is the default** → OctoMap is **not** started by env_sim in your current wiring (see Section 8).
- You should expect GUI windows (RViz + pygame) because `run.launch` explicitly starts them.

---

## 4. Launch Files

### 4.1 `rraaa/launch/run.launch` (used by `services/env_sim.yml`)
Starts:
- `node_carla.py` (`carla_node`) – CARLA bridge + tick loop
- `node_input_display.py` – pygame UI / HUD / keyboard control
- `rviz` – loads `rraaa/rviz_settings/octomap_navi.rviz`
- `converter` – subscribes `/octomap_full`, publishes `/octomap_conv_array`
- `node_vehicle.py` – legacy vehicle-side helper (MiniHawk-style)

**Windows:**
- RViz window
- pygame window
- CARLA Unreal render window only if the CARLA server is run with rendering enabled (headless CARLA → no UE window)

### 4.2 `rraaa/launch/run_backup.launch` (NOT used unless you rewire the service)
Adds:
- `octomap_server_node` with `cloud_in` remapped to `/carla_node/lidar_point_cloud`

**Important:** this launch is *not* used by current `env_sim` service (and in current setup mapping is handled by the `mapper` service).

---

## 5. CARLA Time Stepping (Synchronous Tick) and What “Sync” Means Here

### 5.1 Supported modes (code capability)
`tools/environment.py` supports:
- **Synchronous mode**: `world.tick()` + `fixed_delta_seconds = 0.1`
- **Asynchronous mode**: `world.wait_for_tick()`

### 5.2 Current behavior (code reality)
`node_carla.py` parses `--asynch` but then forces `args.asynch = False` afterward.
**Result:** CARLA stepping is effectively always **client-driven synchronous tick** with `fixed_delta_seconds = 0.1` → **10 Hz simulation step**.

### 5.3 Tick-cycle publish order
Within one `Environment.tick()` call the order is:

1. `broadcast_tf()`
2. `publish_camera_image()`
3. `publish_lidar()`
4. `publish_states()`
5. `world.tick()` (sync mode)
6. update “complex objects”

This is a standard “publish current buffers, then advance” pipeline.

---

## 6. Vehicle Model ↔ Environment Coupling (Pose Injection)

This is the **actual** Vehicle↔Environment synchronization mechanism.

### 6.1 Ego vehicle is kinematic in CARLA
The ego actor is configured as:
- autopilot OFF
- physics simulation OFF
- gravity OFF

CARLA is used mainly for:
- sensor simulation and rendering
- traffic/environment context

### 6.2 Pose input 
topic and transform application
`Environment` subscribes to:
- `/{ego_vehicle.type}/pose` (`geometry_msgs/PoseStamped`)

Callback behavior (`callback_jax_guam_pose`):
- Extract `(X,Y,Z)` and quaternion
- Convert quaternion → Euler
- Construct CARLA transform and apply:
  - `self.ego_vehicle.set_transform(transform)`

### 6.3 Operational meaning
- `env_sim` ticks CARLA at **10 Hz**
- vehicle dynamics can publish pose faster (e.g., JaxGUAM publishes at 200 Hz)
- each CARLA tick effectively uses the **most recently received** pose

This is **local partial synchronization** (pose injection aligned to environment ticks), not a global multi-service barrier.

---

## 7. ROS Topics Published by `env_sim`

### 7.1 TF frames
`broadcast_tf()` publishes:
- `map → vehicle`
- `vehicle → sensor`

Both transforms are timestamped with `rospy.Time.now()`.

### 7.2 Camera topics (`sensor_msgs/Image`)
Published by `publish_camera_image()` (header stamped `rospy.Time.now()`):

- `/carla_node/cam_left/image_raw`
- `/carla_node/cam_front/image_raw`
- `/carla_node/cam_right/image_raw`
- `/carla_node/cam_back/image_raw`
- `/carla_node/cam_up/image_raw`
- `/carla_node/cam_down/image_raw`
- `/carla_node/cam_overview/image_raw`

### 7.3 LiDAR topics (`sensor_msgs/PointCloud2`)
**Key fact:** the “main” LiDAR topic is *disabled* in code.

- `/carla_node/lidar_point_cloud` publisher is commented out
- Instead, **directional LiDAR** topics are actively published:

  - `/carla_node/lidar_point_cloud_down`
  - `/carla_node/lidar_point_cloud_up`
  - `/carla_node/lidar_point_cloud_left`
  - `/carla_node/lidar_point_cloud_right`
  - `/carla_node/lidar_point_cloud_back`
  - `/carla_node/lidar_point_cloud_forward`

Details:
- points are mirrored in Y: `points[:, 1] = -points[:, 1]`
- `header.frame_id = "sensor"`
- `header.stamp` is not explicitly set here (directional clouds may have stamp = 0)

### 7.4 Debug/state topics (`std_msgs/Float32MultiArray`)
- `/carla_node/world_state` (server/client FPS)
- `/carla_node/vehicles_state` (compact table used by the UI node)

---

## 8. Mapping / OctoMap in Your Current Wiring (Now Deterministic)

### 8.1 What starts mapping (from `services/mapper.yml` + `mapper.zip`)
Your `mapper` service launches:
- ROS package: `mapper`
- Launch file: `mapper.launch`

`mapper/launch/mapper.launch` starts:

1) `octomap_server_node` (pkg `octomap_server`, name `octomap_server`)
   - params:
     - `resolution = 0.5`
     - `frame_id = map`, `base_frame_id = map`
     - `sensor_model/max_range = 50.0`
     - `occupancy_min_z = 3.0`, `occupancy_max_z = 200.0`
     - ground filtering is present but commented out
   - remap:
     - `cloud_in` → `/carla_node/lidar_point_cloud`

2) `carla_merged_lidar_publisher.py` (pkg `mapper`, name `carla_merged_lidar_publisher`)
   - subscribes the **directional** LiDAR topics published by `env_sim`:
     - `/carla_node/lidar_point_cloud_down|up|left|right|back|forward`
   - publishes a merged PointCloud2 to:
     - `/carla_node/lidar_point_cloud`
   - publish timer: 10 Hz
   - merged header:
     - `stamp = rospy.Time.now()`
     - `frame_id = "sensor"`

**This is why mapping works even though `env_sim` does not publish `/carla_node/lidar_point_cloud`:**  
the mapper package synthesizes that merged topic from the directional clouds.

### 8.2 OctoMap outputs (confirmed from vendored octomap_server source)
The vendored `octomap_server` in `env_sim.zip` advertises (global namespace):

- `/octomap_full`
- `/octomap_binary`
- `/octomap_point_cloud_centers`
- `/projected_map`
- `/occupied_cells_vis_array`
- `/free_cells_vis_array`

### 8.3 Downstream dependencies (what consumes OctoMap)
- `env_sim` `converter` node (`rraaa/src/convert.cpp`) subscribes `/octomap_full` and publishes `/octomap_conv_array`
- `rrt_planner` consumes `/octomap_point_cloud_centers` for replanning

So with `mapper` service running, both:
- the converter pipeline, and
- the RRT planner’s mapping dependency
should be satisfied end-to-end.

---

## 9. Reset / Episode Lifecycle Hooks (CARLA Node)

`node_carla.py` uses ROS params to coordinate resets:
- `reset_called`
- `episode_done` + `done_ack`

When triggered it calls `Environment.reset()` which teleports the ego vehicle to a new spawn point.

---

## 10. Practical Debug Checklist

### 10.1 Confirm mapping pipeline is live
```bash
rosnode list | egrep "octomap|merged_lidar|carla"
rostopic info /carla_node/lidar_point_cloud
rostopic info /octomap_point_cloud_centers
rostopic info /octomap_full
```

Expected publishers:
- `/carla_node/lidar_point_cloud` → `carla_merged_lidar_publisher`
- `/octomap_*` → `octomap_server`

### 10.2 Confirm planner inputs are satisfied (for RRT planner scenarios)
```bash
rostopic hz /octomap_point_cloud_centers
rostopic echo /octomap_point_cloud_centers -n 1
```

### 10.3 Common failure modes
- **No `/carla_node/lidar_point_cloud`**: mapper service not running, or directional clouds missing
- **Octomap has TF errors**: check TF chain `map → ve