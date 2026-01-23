# AirTaxiSim Perception Module Documentation

## Overview

The `perception` folder contains the perception pipeline components responsible for processing sensor data (RGB images and LiDAR point clouds) and extracting relevant information for autonomous navigation. The module includes baseline solutions for object detection, landing pad detection, and verifiable obstacle detection.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Perception Module                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Sensor Inputs                                                  │
│   ┌─────────────────────┐     ┌─────────────────────────────┐   │
│   │   RGB Camera        │     │        LiDAR                │   │
│   │   Images            │     │     Point Clouds            │   │
│   └──────────┬──────────┘     └─────────────┬───────────────┘   │
│              │                              │                    │
│              ▼                              ▼                    │
│   ┌──────────────────────┐     ┌────────────────────────────┐   │
│   │  Image Processing    │     │   Point Cloud Processing   │   │
│   │  ┌──────────────┐    │     │  ┌────────────────────┐    │   │
│   │  │   YOLOv5     │    │     │  │  Depth Clustering  │    │   │
│   │  │  Detection   │    │     │  │                    │    │   │
│   │  └──────────────┘    │     │  └────────────────────┘    │   │
│   │  ┌──────────────┐    │     │  ┌────────────────────┐    │   │
│   │  │  Landing Pad │    │     │  │    Point Cloud     │    │   │
│   │  │  Detection   │    │     │  │     Merger         │    │   │
│   │  └──────────────┘    │     │  └────────────────────┘    │   │
│   └──────────┬───────────┘     └────────────┬───────────────┘   │
│              │                              │                    │
│              └──────────────┬───────────────┘                    │
│                             ▼                                    │
│              ┌────────────────────────────────┐                  │
│              │        Sensor Fusion           │                  │
│              │   (Occupancy Grid Generation)  │                  │
│              └────────────────────────────────┘                  │
│                             │                                    │
│                             ▼                                    │
│              ┌────────────────────────────────┐                  │
│              │      Perception Outputs        │                  │
│              │  • Detected Objects            │                  │
│              │  • Occupancy Grid              │                  │
│              │  • Landing Pad Location        │                  │
│              └────────────────────────────────┘                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. YOLOv5 Object Detection

Real-time object detection using YOLOv5:

```yaml
yolov5:
  model: yolov5s                    # Options: yolov5n, yolov5s, yolov5m, yolov5l, yolov5x
  confidence_threshold: 0.5
  iou_threshold: 0.45
  classes:                          # Classes to detect
    - vehicle
    - drone
    - building
    - pedestrian
    - vertipad
  input_size: [640, 640]
  device: cuda                      # Options: cuda, cpu
```

**Detection Pipeline:**

```
┌─────────────────────────────────────────────────────────────────┐
│                 YOLOv5 Detection Pipeline                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  RGB Image ──► Preprocessing ──► YOLO Inference ──► NMS         │
│                    │                   │              │          │
│                    ▼                   ▼              ▼          │
│              Resize/Normalize    Feature Maps   Filtered Boxes   │
│                                                       │          │
│                                                       ▼          │
│                                              Detected Objects    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Landing Pad Detection

Specialized detection for vertipad identification:

```yaml
landing_pad_detection:
  method: yolov5_custom             # Custom-trained model
  model_path: models/vertipad_detector.pt
  confidence_threshold: 0.7
  output_pose: true                 # Estimate 6-DOF pose
```

### 3. Depth Clustering (Verifiable Obstacle Detection)

LiDAR-based obstacle detection for safety-critical applications:

```yaml
depth_clustering:
  enabled: true
  angle_threshold: 10               # degrees
  min_cluster_size: 50              # minimum points per cluster
  max_cluster_size: 10000
  ground_removal:
    enabled: true
    sensor_height: 0.5              # meters above ground
    max_ground_angle: 5             # degrees
```

**Algorithm Features:**
- Range image-based segmentation
- Fast online operation
- Verifiable detection guarantees
- Used in Perception Simplex safety architecture

### 4. Point Cloud Processing

Multi-sensor point cloud fusion:

```yaml
point_cloud_processing:
  merger:
    enabled: true
    topics:
      - /lidar_top/points
      - /lidar_front/points
    output_topic: /merged_points
    transform_frame: base_link
  
  filtering:
    voxel_size: 0.1                 # Downsampling resolution (m)
    remove_outliers: true
    radius_search: 0.3
    min_neighbors: 5
```

### 5. Octomap Generation

3D occupancy mapping from point clouds:

```yaml
octomap:
  resolution: 0.5                   # Meters per voxel
  sensor_model:
    hit_probability: 0.7
    miss_probability: 0.4
  clamping_thresholds:
    min: 0.12
    max: 0.97
  max_range: 100.0                  # Maximum sensor range (m)
```

## ROS Interface

### Subscribed Topics

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/camera/image_raw` | sensor_msgs/Image | RGB camera images |
| `/camera/depth` | sensor_msgs/Image | Depth images |
| `/lidar/points` | sensor_msgs/PointCloud2 | LiDAR point cloud |
| `/lidar_*/points` | sensor_msgs/PointCloud2 | Additional LiDAR sensors |

### Published Topics

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/perception/objects` | DetectedObjectArray | Detected objects |
| `/perception/occupancy` | OccupancyGrid3D | 3D occupancy grid |
| `/perception/landing_pad` | PoseStamped | Landing pad pose |
| `/perception/octomap` | octomap_msgs/Octomap | Octomap representation |
| `/perception/clusters` | PointCloud2 | Clustered point cloud |

## Perception Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                   Perception Workflow                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Sensor Data Acquisition                                      │
│     └──► Subscribe to camera and LiDAR topics                   │
│     └──► Synchronize multi-sensor data                          │
│                                                                  │
│  2. Image Processing Branch                                      │
│     └──► Preprocess images (resize, normalize)                  │
│     └──► Run YOLOv5 inference                                   │
│     └──► Filter and post-process detections                     │
│                                                                  │
│  3. Point Cloud Processing Branch                                │
│     └──► Merge multi-LiDAR point clouds                         │
│     └──► Remove ground points                                   │
│     └──► Apply depth clustering                                 │
│     └──► Generate 3D bounding boxes                             │
│                                                                  │
│  4. Sensor Fusion                                                │
│     └──► Associate camera and LiDAR detections                  │
│     └──► Generate unified object list                           │
│                                                                  │
│  5. Octomap Update                                               │
│     └──► Integrate point cloud into octomap                     │
│     └──► Publish occupancy grid                                 │
│                                                                  │
│  6. Output Generation                                            │
│     └──► Publish detected objects                               │
│     └──► Publish occupancy grid to planner                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Configuration

### Full Configuration Example

```yaml
# perception configuration
perception:
  # General settings
  update_rate: 10                   # Hz
  
  # Camera processing
  camera:
    enabled: true
    topic: /camera/image_raw
    detector: yolov5
    
  # YOLOv5 settings
  yolov5:
    model: yolov5s
    weights: yolov5s.pt
    confidence: 0.5
    iou: 0.45
    device: cuda
    
  # Landing pad detection
  landing_pad:
    enabled: true
    model: vertipad_detector.pt
    confidence: 0.7
    
  # LiDAR processing
  lidar:
    enabled: true
    topics:
      - /lidar_top/points
      - /lidar_front/points
    
  # Depth clustering
  depth_clustering:
    enabled: true
    angle_threshold: 10
    min_cluster_size: 50
    
  # Octomap
  octomap:
    enabled: true
    resolution: 0.5
    max_range: 100.0
```

## Implementation Examples

### YOLOv5 Detection Node

```python
#!/usr/bin/env python3
import rospy
import torch
import cv2
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
from airtaxisim_msgs.msg import DetectedObject, DetectedObjectArray

class YOLOv5Detector:
    def __init__(self):
        rospy.init_node('yolov5_detector')
        
        # Load model
        self.model = torch.hub.load('ultralytics/yolov5', 'yolov5s')
        self.model.conf = rospy.get_param('~confidence', 0.5)
        
        # CV Bridge
        self.bridge = CvBridge()
        
        # Publishers
        self.detection_pub = rospy.Publisher(
            '/perception/objects', 
            DetectedObjectArray, 
            queue_size=1
        )
        
        # Subscribers
        rospy.Subscriber('/camera/image_raw', Image, self.image_callback)
        
    def image_callback(self, msg):
        # Convert ROS image to OpenCV
        cv_image = self.bridge.imgmsg_to_cv2(msg, 'bgr8')
        
        # Run inference
        results = self.model(cv_image)
        
        # Process results
        detections = DetectedObjectArray()
        detections.header = msg.header
        
        for *box, conf, cls in results.xyxy[0]:
            obj = DetectedObject()
            obj.class_name = self.model.names[int(cls)]
            obj.confidence = float(conf)
            obj.center.x = (box[0] + box[2]) / 2
            obj.center.y = (box[1] + box[3]) / 2
            detections.objects.append(obj)
            
        self.detection_pub.publish(detections)

if __name__ == '__main__':
    detector = YOLOv5Detector()
    rospy.spin()
```

### Depth Clustering Node

```python
#!/usr/bin/env python3
import rospy
import numpy as np
from sensor_msgs.msg import PointCloud2
import sensor_msgs.point_cloud2 as pc2

class DepthClustering:
    def __init__(self):
        rospy.init_node('depth_clustering')
        
        # Parameters
        self.angle_threshold = rospy.get_param('~angle_threshold', 10)
        self.min_cluster_size = rospy.get_param('~min_cluster_size', 50)
        
        # Publisher
        self.cluster_pub = rospy.Publisher(
            '/perception/clusters', 
            PointCloud2, 
            queue_size=1
        )
        
        # Subscriber
        rospy.Subscriber('/merged_points', PointCloud2, self.pointcloud_callback)
        
    def pointcloud_callback(self, msg):
        # Convert to numpy array
        points = np.array(list(pc2.read_points(msg, field_names=("x", "y", "z"))))
        
        # Create range image
        range_image = self.create_range_image(points)
        
        # Perform clustering
        labels = self.cluster(range_image)
        
        # Extract clusters
        clusters = self.extract_clusters(points, labels)
        
        # Publish results
        self.publish_clusters(clusters, msg.header)

if __name__ == '__main__':
    clustering = DepthClustering()
    rospy.spin()
```

## Safety-Critical Perception

### Perception Simplex Architecture

For safety-critical applications, AirTaxiSim supports a Perception Simplex architecture:

```
┌─────────────────────────────────────────────────────────────────┐
│                  Perception Simplex                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────┐     ┌─────────────────────────────┐   │
│   │  Advanced Detector  │     │   Verified Detector         │   │
│   │  (e.g., YOLOv5)     │     │   (Depth Clustering)        │   │
│   └──────────┬──────────┘     └─────────────┬───────────────┘   │
│              │                              │                    │
│              └──────────────┬───────────────┘                    │
│                             ▼                                    │
│              ┌────────────────────────────────┐                  │
│              │        Decision Module         │                  │
│              │   (Select based on safety)     │                  │
│              └────────────────────────────────┘                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Performance Metrics

| Metric | Description |
|--------|-------------|
| Detection Latency | Time from image to detection output |
| Detection Accuracy | mAP on validation set |
| Point Cloud Processing Time | Time to process LiDAR frame |
| False Positive Rate | Incorrect detections |
| False Negative Rate | Missed detections |

## Future Enhancements

1. **Transformer-based Detection**: DETR and variants
2. **3D Object Detection**: PointPillars, CenterPoint
3. **Semantic Segmentation**: Scene understanding
4. **Tracking**: Multi-object tracking integration

---

*The perception module is designed to be modular, supporting easy integration of custom detection and processing algorithms.*
