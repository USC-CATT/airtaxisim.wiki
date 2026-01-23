# AirTaxiSim Utils Folder Documentation

## Overview

The `utils` folder contains shared utilities used by the host scripts and made available to each containerized service. These utilities provide essential functionalities to support the simulation framework, including container services management, configuration management, logging, and container-to-host communication.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Utilities Module                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │              Container Management                         │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │   Service   │  │   Health    │  │    Lifecycle    │   │  │
│   │  │  Discovery  │  │   Checks    │  │   Management    │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │             Configuration Management                      │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │   YAML      │  │  Includes   │  │   Validation    │   │  │
│   │  │   Parsing   │  │  Resolution │  │                 │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                   Logging System                          │  │
│   │  ┌─────────────────────────────────────────────────────┐ │  │
│   │  │  Loguru-based Logging • Multi-Level • Formatting    │ │  │
│   │  └─────────────────────────────────────────────────────┘ │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │              Communication Utilities                      │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │   Host ↔    │  │    ROS      │  │     File        │   │  │
│   │  │  Container  │  │   Helpers   │  │    System       │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Container Management

Utilities for managing Docker container services:

```python
# container_manager.py
import subprocess
import docker

class ContainerManager:
    """Manages Docker container lifecycle"""
    
    def __init__(self):
        self.client = docker.from_env()
        self.services = {}
        
    def start_service(self, service_name, config):
        """Start a Docker service"""
        container = self.client.containers.run(
            image=config['image'],
            name=service_name,
            detach=True,
            network=config.get('network', 'airtaxisim_network'),
            volumes=config.get('volumes', {}),
            environment=config.get('environment', {}),
            runtime='nvidia' if config.get('gpu', False) else None
        )
        self.services[service_name] = container
        return container
        
    def stop_service(self, service_name):
        """Stop a Docker service"""
        if service_name in self.services:
            self.services[service_name].stop()
            self.services[service_name].remove()
            del self.services[service_name]
            
    def health_check(self, service_name):
        """Check if service is healthy"""
        if service_name not in self.services:
            return False
        container = self.services[service_name]
        container.reload()
        return container.status == 'running'
        
    def get_logs(self, service_name, tail=100):
        """Get service logs"""
        if service_name in self.services:
            return self.services[service_name].logs(tail=tail).decode()
        return None
```

### 2. Configuration Management

YAML configuration parsing with include support:

```python
# config_manager.py
import yaml
import os
from pathlib import Path

class ConfigManager:
    """Manages hierarchical YAML configuration"""
    
    def __init__(self, base_path='configs'):
        self.base_path = Path(base_path)
        self.config = {}
        
    def load(self, config_file):
        """Load configuration with include resolution"""
        filepath = self.base_path / config_file
        with open(filepath, 'r') as f:
            raw_config = yaml.safe_load(f)
            
        # Resolve includes
        self.config = self._resolve_includes(raw_config, filepath.parent)
        return self.config
        
    def _resolve_includes(self, config, base_dir):
        """Recursively resolve include statements"""
        if isinstance(config, dict):
            if 'include' in config:
                include_path = base_dir / config['include']
                with open(include_path, 'r') as f:
                    included = yaml.safe_load(f)
                # Merge included config (included values are defaults)
                included = self._resolve_includes(included, include_path.parent)
                for key, value in config.items():
                    if key != 'include':
                        included[key] = value
                return included
            else:
                return {k: self._resolve_includes(v, base_dir) 
                        for k, v in config.items()}
        elif isinstance(config, list):
            return [self._resolve_includes(item, base_dir) for item in config]
        else:
            return config
            
    def get(self, key_path, default=None):
        """Get configuration value by dot-separated path"""
        keys = key_path.split('.')
        value = self.config
        for key in keys:
            if isinstance(value, dict) and key in value:
                value = value[key]
            else:
                return default
        return value
        
    def validate(self, schema):
        """Validate configuration against schema"""
        # Implementation using jsonschema or similar
        pass
```

### 3. Logging System

Centralized logging using Loguru:

```python
# logging_utils.py
from loguru import logger
import sys

def setup_logging(level='INFO', log_file=None):
    """Configure logging for AirTaxiSim"""
    
    # Remove default handler
    logger.remove()
    
    # Console output with color
    logger.add(
        sys.stderr,
        level=level,
        format="<green>{time:HH:mm:ss}</green> | "
               "<level>{level: <8}</level> | "
               "<cyan>{name}</cyan>:<cyan>{function}</cyan>:<cyan>{line}</cyan> | "
               "<level>{message}</level>",
        colorize=True
    )
    
    # File output
    if log_file:
        logger.add(
            log_file,
            level=level,
            format="{time:YYYY-MM-DD HH:mm:ss} | {level: <8} | {name}:{function}:{line} | {message}",
            rotation="10 MB",
            retention="7 days",
            compression="gz"
        )
        
    return logger

# Pre-configured loggers for different components
def get_logger(component_name):
    """Get a logger for a specific component"""
    return logger.bind(component=component_name)
```

### 4. ROS Utilities

Helper functions for ROS operations:

```python
# ros_utils.py
import rospy
from geometry_msgs.msg import Pose, PoseStamped, Point, Quaternion

def pose_to_dict(pose):
    """Convert ROS Pose to dictionary"""
    return {
        'position': {
            'x': pose.position.x,
            'y': pose.position.y,
            'z': pose.position.z
        },
        'orientation': {
            'x': pose.orientation.x,
            'y': pose.orientation.y,
            'z': pose.orientation.z,
            'w': pose.orientation.w
        }
    }

def dict_to_pose(d):
    """Convert dictionary to ROS Pose"""
    pose = Pose()
    pose.position.x = d['position']['x']
    pose.position.y = d['position']['y']
    pose.position.z = d['position']['z']
    pose.orientation.x = d['orientation']['x']
    pose.orientation.y = d['orientation']['y']
    pose.orientation.z = d['orientation']['z']
    pose.orientation.w = d['orientation']['w']
    return pose

def wait_for_service(service_name, timeout=30):
    """Wait for ROS service to become available"""
    try:
        rospy.wait_for_service(service_name, timeout=timeout)
        return True
    except rospy.ROSException:
        return False

def wait_for_topic(topic_name, msg_type, timeout=30):
    """Wait for ROS topic to have a publisher"""
    start_time = rospy.Time.now()
    while (rospy.Time.now() - start_time).to_sec() < timeout:
        if rospy.get_num_connections(topic_name) > 0:
            return True
        rospy.sleep(0.1)
    return False
```

### 5. Coordinate Transformations

Utilities for coordinate system conversions:

```python
# transforms.py
import numpy as np
from scipy.spatial.transform import Rotation

def carla_to_ros(position, orientation):
    """Convert CARLA coordinates to ROS (ENU)"""
    # CARLA uses left-handed, ROS uses right-handed (ENU)
    ros_position = np.array([
        position[0],     # X stays X
        -position[1],    # Y is negated
        position[2]      # Z stays Z
    ])
    
    # Convert rotation
    # CARLA: roll, pitch, yaw (degrees)
    # ROS: quaternion
    r = Rotation.from_euler('xyz', [
        np.radians(orientation[0]),
        -np.radians(orientation[1]),
        -np.radians(orientation[2])
    ])
    
    return ros_position, r.as_quat()

def ros_to_carla(position, quaternion):
    """Convert ROS coordinates to CARLA"""
    carla_position = np.array([
        position[0],
        -position[1],
        position[2]
    ])
    
    r = Rotation.from_quat(quaternion)
    euler = r.as_euler('xyz', degrees=True)
    carla_orientation = np.array([
        euler[0],
        -euler[1],
        -euler[2]
    ])
    
    return carla_position, carla_orientation

def ned_to_enu(position):
    """Convert NED to ENU coordinates"""
    return np.array([position[1], position[0], -position[2]])

def enu_to_ned(position):
    """Convert ENU to NED coordinates"""
    return np.array([position[1], position[0], -position[2]])
```

### 6. File System Utilities

Common file operations:

```python
# file_utils.py
import os
import shutil
import json
import yaml
from pathlib import Path

def ensure_dir(path):
    """Ensure directory exists"""
    Path(path).mkdir(parents=True, exist_ok=True)
    
def cleanup_dir(path, pattern='*'):
    """Clean up files matching pattern in directory"""
    import glob
    for f in glob.glob(os.path.join(path, pattern)):
        if os.path.isfile(f):
            os.remove(f)
        elif os.path.isdir(f):
            shutil.rmtree(f)

def save_json(data, filepath):
    """Save data to JSON file"""
    ensure_dir(os.path.dirname(filepath))
    with open(filepath, 'w') as f:
        json.dump(data, f, indent=2)

def load_json(filepath):
    """Load data from JSON file"""
    with open(filepath, 'r') as f:
        return json.load(f)

def save_yaml(data, filepath):
    """Save data to YAML file"""
    ensure_dir(os.path.dirname(filepath))
    with open(filepath, 'w') as f:
        yaml.dump(data, f, default_flow_style=False)

def load_yaml(filepath):
    """Load data from YAML file"""
    with open(filepath, 'r') as f:
        return yaml.safe_load(f)
```

### 7. Metrics Utilities

Calculation and aggregation of metrics:

```python
# metrics_utils.py
import numpy as np

def calculate_path_length(waypoints):
    """Calculate total path length"""
    total = 0
    for i in range(len(waypoints) - 1):
        total += np.linalg.norm(
            np.array(waypoints[i+1]) - np.array(waypoints[i])
        )
    return total

def calculate_path_smoothness(waypoints):
    """Calculate path smoothness (curvature)"""
    if len(waypoints) < 3:
        return 0
        
    curvatures = []
    for i in range(1, len(waypoints) - 1):
        v1 = np.array(waypoints[i]) - np.array(waypoints[i-1])
        v2 = np.array(waypoints[i+1]) - np.array(waypoints[i])
        
        # Curvature approximation
        if np.linalg.norm(v1) > 0 and np.linalg.norm(v2) > 0:
            cos_angle = np.dot(v1, v2) / (np.linalg.norm(v1) * np.linalg.norm(v2))
            curvatures.append(np.arccos(np.clip(cos_angle, -1, 1)))
            
    return np.mean(curvatures) if curvatures else 0

def aggregate_results(results_list):
    """Aggregate multiple simulation results"""
    aggregated = {
        'total_runs': len(results_list),
        'successful_runs': sum(1 for r in results_list if r.get('success', False)),
        'average_duration': np.mean([r.get('duration', 0) for r in results_list]),
        'average_distance': np.mean([r.get('distance', 0) for r in results_list]),
        'collision_rate': sum(1 for r in results_list if r.get('collision', False)) / len(results_list),
    }
    return aggregated
```

## Utility Structure

```
utils/
├── __init__.py
├── container_manager.py
├── config_manager.py
├── logging_utils.py
├── ros_utils.py
├── transforms.py
├── file_utils.py
├── metrics_utils.py
└── visualization/
    ├── __init__.py
    ├── plot_trajectory.py
    └── plot_metrics.py
```

## Usage Examples

### Configuration Loading

```python
from utils.config_manager import ConfigManager

config = ConfigManager()
config.load('single-static-jaxguam.yml')

# Access values
vehicle_type = config.get('ego_vehicle.include')
planner_type = config.get('ego_vehicle.planner.type')
```

### Logging

```python
from utils.logging_utils import setup_logging, get_logger

setup_logging(level='DEBUG', log_file='simulation.log')
logger = get_logger('perception')

logger.info("Starting perception module")
logger.debug("Processing frame {}", frame_id)
logger.error("Detection failed: {}", error_msg)
```

### Container Management

```python
from utils.container_manager import ContainerManager

manager = ContainerManager()

# Start services
manager.start_service('perception', {
    'image': 'airtaxisim/perception:latest',
    'gpu': True,
    'volumes': {'/data': {'bind': '/app/data', 'mode': 'rw'}}
})

# Check health
if manager.health_check('perception'):
    print("Perception service is running")

# Stop services
manager.stop_service('perception')
```

## Dependencies

The utilities module requires minimal dependencies to ensure portability:

```
# Standard library only for host scripts
loguru>=0.5.0        # Only external dependency for host

# Additional for containerized services
pyyaml>=5.4.0
numpy>=1.21.0
scipy>=1.7.0
```

---

*The utilities module provides essential shared functionality across all AirTaxiSim components.*
