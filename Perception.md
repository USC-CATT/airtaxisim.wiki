## 1. Scope and Position in the AirTaxiSim Stack

The `perception/` directory contains **multiple independent ROS packages** that operate on simulator sensor streams:

- `mapper/` – **multi-LiDAR merge + OctoMap** launch (mapping backbone for planners)
- `verifiable_od/` – **geometry-based LiDAR obstacle detection** (depth clustering)
- `yolov5/` – **learning-based 2D detection + tracking** on RGB images (Ultralytics YOLO + SORT)

Perception modules **do not** perform planning or vehicle control. They publish outputs that other subsystems may subscribe to.

In `single-static-jaxguam.yml`, only the mapping path is enabled by default:
- `mapper` service is enabled
- `yolov5` and `verifiable_od` services are present but commented out (disabled by default)

Current “baseline” run typically uses perception only for **mapping (OctoMap)** and not for YOLO or depth clustering.
```
┌─────────────────────────────────────────────────────────────────┐
│                    Perception Pipeline                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐    │
│   │ env_sim (CARLA bridge)                                   │    │
│   │  - publishes camera images                               │    │
│   │    /carla_node/cam_*/image_raw (sensor_msgs/Image)       │    │
│   │  - publishes multiple LiDAR point clouds                 │    │
│   │    /carla_node/lidar_point_cloud_* (PointCloud2)         │    │
│   └─────────────────────────────────────────────────────────┘    │
│                    │                         │                   │
│                    ▼                         ▼                   │
│   ┌───────────────────────────────┐   ┌───────────────────────┐ │
│   │ YOLOv5 + SORT (node_yolo.py)  │   │ Mapper (lidar merge)   │ │
│   │ - subscribe cam_down image    │   │ - subscribe multiple   │ │
│   │ - publish /yolo_node/*        │   │   lidar topics         │ │
│   └───────────────────────────────┘   │ - publish merged cloud │ │
│                    │                   │   /carla_node/lidar_   │ │
│                    ▼                   │   point_cloud          │ │
│   ┌───────────────────────────────┐   └───────────┬───────────┘ │
│   │ Optional: Landing controller  │               ▼             │
│   │ (consumes YOLO predictions)   │     ┌─────────────────────┐ │
│   └───────────────────────────────┘     │ Octomap Server       │ │
│                                         │ (started by mapper)  │ │
│                                         │ - subscribe merged   │ │
│                                         │   cloud              │ │
│                                         │ - publish point      │ │
│                                         │   centers + maps     │ │
│                                         └─────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```
---

## 2. Directory Structure

```
perception/
├── mapper/
│   ├── Dockerfile
│   ├── package.xml
│   ├── CMakeLists.txt
│   ├── launch/mapper.launch
│   └── script/carla_merged_lidar_publisher.py
│
├── verifiable_od/
│   ├── Dockerfile
│   ├── package.xml
│   ├── CMakeLists.txt
│   └── src/verifiable_od_node.cpp   (+ depth_clustering third-party sources)
│
└── yolov5/
    ├── Dockerfile
    ├── package.xml
    ├── CMakeLists.txt
    ├── script/node_yolo.py
    └── yolov5/   (a vendored upstream YOLOv5 repo; node implementation uses Ultralytics API)
```

---

## 3. System-Level Dataflow (How Perception Connects to env_sim + planning)

### 3.1 LiDAR mapping backbone
`env_sim` publishes **six directional LiDAR point clouds** (e.g., `..._down`, `..._up`, ...).  
The perception `mapper` package merges them into **one** topic and feeds OctoMap:

```
env_sim directional LiDARs (PointCloud2)
  └── /carla_node/lidar_point_cloud_down|up|left|right|back|forward
        │
        ▼
  mapper/carla_merged_lidar_publisher.py  (merge @ 10 Hz)
        │ publishes
        ▼
      /carla_node/lidar_point_cloud
        │ (cloud_in)
        ▼
  octomap_server_node  →  /octomap_point_cloud_centers, /octomap_full, ...
        │
        ▼
  rrt_planner  subscribes /octomap_point_cloud_centers (replanning)
```

### 3.2 RGB detection path (optional)
`yolov5/script/node_yolo.py` subscribes a single RGB topic and publishes 2D detections + tracked frames.

---

## 4. `mapper/` Package (Multi-LiDAR Merge + OctoMap Launch)

### 4.1 What it actually provides
This package is more than “LiDAR preprocessing”: it provides a **full mapping launch** that starts:

1) `octomap_server_node` (from ROS `octomap_server`)  
2) `carla_merged_lidar_publisher.py` (multi-LiDAR merger)

### 4.2 Launch file: `mapper/launch/mapper.launch`
It launches `octomap_server_node` with key parameters (from the file):

- `resolution = 0.5`
- `frame_id = map`
- `base_frame_id = map`
- `sensor_model/max_range = 50.0`
- `occupancy_min_z = 3.0`
- `occupancy_max_z = 200.0`
- remap: `cloud_in → /carla_node/lidar_point_cloud`

It also starts the multi-LiDAR merger node `carla_merged_lidar_publisher.py`.

> Note: the launch sets `<param name="use_sim_time" value="true" />` **inside the node tag**, which is a *private param*.  
> If you actually intend ROS simulated time, ensure global `/use_sim_time` is set and `/clock` is published; otherwise this private param is typically ignored by ROS time.

### 4.3 `carla_merged_lidar_publisher.py`: Topics and behavior

**Subscribes** (PointCloud2):
- /carla_node/lidar_point_cloud_back, /carla_node/lidar_point_cloud_down, /carla_node/lidar_point_cloud_forward, /carla_node/lidar_point_cloud_left, /carla_node/lidar_point_cloud_right, /carla_node/lidar_point_cloud_up

**Publishes** (PointCloud2):
- `/carla_node/lidar_point_cloud`

**Behavior**:
- Stores the latest message per directional topic
- Every 0.1s (10 Hz), concatenates all points and republishes as one merged cloud
- Sets `header.stamp = rospy.Time.now()` and `header.frame_id = "sensor"`

### 4.4 Dockerfile readiness
- `mapper/Dockerfile` is **self-contained**: it `COPY`s the package into `/catkin_ws/src/mapper`, installs octomap deps, and runs `catkin_make`.
- This is the only perception Dockerfile in `perception.zip` that is complete enough to build/run without additional volume mounts.

---

## 5. `verifiable_od/` Package (Depth Clustering Obstacle Detection)

### 5.1 Purpose
`verifiable_od` runs a geometry-based LiDAR segmentation pipeline based on the included depth clustering library.

### 5.2 ROS interfaces (from `verifiable_od_node.cpp`)

**Subscribes**:
- `/carla_node/lidar_point_cloud` (`sensor_msgs/PointCloud2`)  
  (This expects the *merged* LiDAR cloud produced by the mapper pipeline.)

**Publishes**:
- `depth_clustering_bounding_box` (`vision_msgs/Detection3DArray`) — 3D bounding boxes
- `verifiable_od_visulization` (`visualization_msgs/MarkerArray`) — RViz visualization cubes

**Frame conventions**
- Visualization markers are published with `frame_id = "sensor"`.
- `Detection3DArray` is filled with bounding boxes but **no header** is set in the current implementation (downstream consumers may need to handle that).

**Orientation caveat**
- The node encodes a single rotation scalar into the quaternion fields in a nonstandard way (`x=sin(rot)`, `y=cos(rot)`, `z=0`, `w=0`). If you need proper quaternions, this should be corrected.

### 5.3 Configuration caveat (hard-coded paths)
The node hard-codes:
- config: `/catkin_ws/src/verifiable_od/src/cfg/depth_clustering_config_64.json`
- log directory: `/catkin_ws/src/verifiable_od/src/log`
You should make these ROS params instead of hardcoding.

### 5.4 Dockerfile status
The `verifiable_od/Dockerfile` installs dependencies but **does not copy/build the package** in the provided snapshot. It likely relies on external workspace mounting or additional build steps.

---

## 6. `yolov5/` Package (Ultralytics YOLO + SORT Tracking)

### 6.1 What it actually runs
Despite the directory name, the ROS node is implemented using the **Ultralytics API** and loads a `.pt` model at runtime.

- Node initializes as `perception_node`
- Uses `ultralytics.YOLO(...)` and calls `.predict(...)`
- Also runs **SORT** tracking (`tools/sort.py`)

### 6.2 Model loading behavior (important for reproducibility)
The node searches for `.pt` files under:
- `yolo_directory = os.path.expanduser('~/../catkin_ws/src/yolov5/models')`

and loads the **most recently modified** `.pt` file. If none exist, it raises `FileNotFoundError`.

### 6.3 ROS interfaces (from `yolov5/script/node_yolo.py`)

**Subscribes**:
- `/carla_node/cam_down/image_raw` (`sensor_msgs/Image`)

**Publishes**:
- `/yolo_node/yolo_predictions` (`std_msgs/Float32MultiArray`) — YOLO detections matrix
- `/yolo_node/yolo_pred_frame` (`sensor_msgs/Image`) — image with YOLO boxes
- `/yolo_node/sort_mot_predictions` (`std_msgs/Float32MultiArray`) — SORT tracks matrix
- `/yolo_node/sort_mot_frame` (`sensor_msgs/Image`) — image with SORT tracks

### 6.4 Message formats (what consumers should assume)

Both matrices are published via a `Float32MultiArray` packing helper:

- YOLO detections: **N×6** rows: `[x1, y1, x2, y2, confidence, class]`
- SORT tracks: **N×5** rows: `[x1, y1, x2, y2, track_id]`

**Semantic filtering behavior**
The node attempts to filter detections where `class == 0` and treats label 0 as “helipad” for downstream logic / tracking. In practice, it may publish only that subset (and publishes a `[[1]]` sentinel on exceptions).

### 6.5 Dockerfile status
The `yolov5/Dockerfile` installs ROS + PyTorch + Ultralytics, but **does not copy/build the package** in the provided snapshot. Like `verifiable_od`, it likely assumes external mounting or additional build steps.

---

## 7. What Perception Provides vs. Does Not Provide (Corrected)

### Provided (verified in code)
- Multi-LiDAR merge to a single `PointCloud2` topic (`/carla_node/lidar_point_cloud`)
- OctoMap generation via `octomap_server_node` when `mapper.launch` is used
- Optional LiDAR obstacle clustering (depth clustering) with 3D bounding boxes
- Optional 2D semantic detection + tracking (Ultralytics YOLO + SORT)

### Not provided (verified / practical)
- A unified “perception pipeline manager” that arbitrates between YOLO and depth clustering
- Cross-modal fusion (RGB+LiDAR) or temporal tracking beyond the optional SORT node (2D only)
- A safety decision layer (Simplex arbitration) — downstream systems must decide how to use outputs

---

## 8. Developer Guidance (Actionable)

### 8.1 If your goal is RRT replanning
Ensure this pipeline is alive:

- `/carla_node/lidar_point_cloud_*` published by `env_sim`
- `/carla_node/lidar_point_cloud` published by `carla_merged_lidar_publisher`
- `/octomap_point_cloud_centers` published by `octomap_server_node`

Then confirm at runtime:
- `rostopic info /octomap_point_cloud_centers`
- `rostopic hz /octomap_point_cloud_centers`

### 8.2 If you want to enable YOLO or verifiable_od
- Add/enable the corresponding services in your scenario YAML
- Ensure the containers/workspaces actually contain the packages (because the provided Dockerfiles for these two are not fully self-contained)

### 8.3 Make configs param-driven
For maintainability:
- `verifiable_od` hard-coded config/log paths should become ROS params
- `yolov5` image topic, model path selection, and class filters should become ROS params
- Add message headers (`stamp`, `frame_id`) consistently for downstream time alignment

---

## 9. Summary

- `perception/` contains **three independent ROS packages**.
- In your current run configuration, the most important one is `mapper/`, because it provides **OctoMap** that drives `rrt_planner` replanning.
- `verifiable_od/` and `yolov5/` are optional add-ons and need additional wiring/build hygiene to be production-ready.
