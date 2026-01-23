# AirTaxiSim Docker Folder Documentation

## Overview

The `docker` folder contains Docker configurations, Dockerfiles, and compose files that enable the modular, containerized architecture of AirTaxiSim. All simulator components (except host scripts) are encapsulated in Docker containers and run as Docker Compose services.

## Docker Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Host Machine                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Host Scripts                            │  │
│  │  • Container management       • Configuration parsing      │  │
│  │  • Service orchestration      • Results aggregation        │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                   │
│                    Docker Compose                                │
│                              │                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                Docker Network (ROS)                        │  │
│  │                                                            │  │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────────┐  │  │
│  │  │ CARLA   │ │Perception│ │ Vehicle │ │  Ground Station │  │  │
│  │  │Container│ │Container │ │Container│ │    Container    │  │  │
│  │  └────┬────┘ └────┬────┘ └────┬────┘ └───────┬─────────┘  │  │
│  │       │           │           │               │            │  │
│  │       └───────────┴───────────┴───────────────┘            │  │
│  │                    ROS Topics                              │  │
│  │                                                            │  │
│  │  ┌──────────────────────────────────────────────────────┐  │  │
│  │  │              Simulation Control Container             │  │  │
│  │  └──────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Container Services

AirTaxiSim uses the following containerized services:

| Service | Description | Primary Function |
|---------|-------------|------------------|
| **environment** | CARLA simulation | Environment rendering, sensor simulation |
| **perception** | Perception pipeline | Object detection, point cloud processing |
| **vehicle_planning** | Vehicle & planning | Physics simulation, path planning |
| **ground_station** | Ground station | Mission control, global targeting |
| **sim_control** | Simulation control | Monitoring, recording, coordination |

## Docker Compose Structure

```yaml
# docker-compose.yml structure
version: '3.8'

services:
  environment:
    build:
      context: ./environment
      dockerfile: Dockerfile
    volumes:
      - ./configs:/app/configs
    networks:
      - ros_network
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
      
  perception:
    build:
      context: ./perception
      dockerfile: Dockerfile
    depends_on:
      - environment
    networks:
      - ros_network
      
  vehicle_planning:
    build:
      context: ./vehicle_planning
      dockerfile: Dockerfile
    depends_on:
      - perception
    networks:
      - ros_network
      
  ground_station:
    build:
      context: ./ground_station
      dockerfile: Dockerfile
    networks:
      - ros_network
      
  sim_control:
    build:
      context: ./sim_control
      dockerfile: Dockerfile
    depends_on:
      - environment
      - perception
      - vehicle_planning
      - ground_station
    networks:
      - ros_network
    volumes:
      - ./logs:/app/logs
      - ./recordings:/app/recordings

networks:
  ros_network:
    driver: bridge
```

## Dockerfile Structure

Each service has its own Dockerfile following this pattern:

```dockerfile
# Base image with ROS Noetic
FROM ros:noetic-ros-base

# Install system dependencies
RUN apt-get update && apt-get install -y \
    python3-pip \
    ros-noetic-cv-bridge \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt /app/
RUN pip3 install -r /app/requirements.txt

# Copy ROS package
COPY . /app/catkin_ws/src/package_name

# Build ROS workspace
WORKDIR /app/catkin_ws
RUN /bin/bash -c "source /opt/ros/noetic/setup.bash && catkin_make"

# Setup entrypoint
COPY entrypoint.sh /
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

## GPU Support

AirTaxiSim requires NVIDIA GPU support for CARLA and ML inference:

```yaml
# Docker Compose GPU configuration
services:
  environment:
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
      - NVIDIA_DRIVER_CAPABILITIES=all
```

**Prerequisites:**
- NVIDIA Docker Toolkit installed
- Docker version >= 19.03
- Compatible NVIDIA GPU (RTX series recommended)

## Inter-Container Communication

### ROS Network

Services communicate using ROS topics over a Docker bridge network:

```
┌─────────────────────────────────────────────────────────────────┐
│                    ROS Topic Communication                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Environment ──────► /camera/image_raw ──────► Perception        │
│                      /lidar/points                               │
│                                                                  │
│  Perception ────────► /detected_objects ─────► Vehicle Planning  │
│                       /occupancy_grid                            │
│                                                                  │
│  Ground Station ────► /target/pose ──────────► Vehicle Planning  │
│                                                                  │
│  Vehicle Planning ──► /vehicle/pose ─────────► Environment       │
│                                                                  │
│  Sim Control ◄──────► All Topics ────────────► Recording         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Non-ROS Communication

Some components use direct network protocols:

- **CARLA Python API**: TCP/IP communication for environment control
- **Host-to-Container**: File system mounts and socket connections

## Volume Mounts

```yaml
volumes:
  # Configuration files
  - ./configs:/app/configs:ro
  
  # Shared utilities
  - ./utils:/app/utils:ro
  
  # Output directories
  - ./logs:/app/logs:rw
  - ./recordings:/app/recordings:rw
  
  # ROS bags
  - ./rosbags:/app/rosbags:rw
```

## Container Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                    Container Lifecycle                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Host Script Parses Configuration                             │
│     └──► Determines required services                            │
│                                                                  │
│  2. Container Setup                                              │
│     └──► Mount file systems                                      │
│     └──► One-time builds (ROS packages)                          │
│                                                                  │
│  3. Service Start                                                │
│     └──► docker-compose up                                       │
│     └──► Health checks                                           │
│                                                                  │
│  4. Simulation Run                                               │
│     └──► ROS communication                                       │
│     └──► Data logging                                            │
│                                                                  │
│  5. Shutdown                                                     │
│     └──► Graceful termination                                    │
│     └──► Results aggregation                                     │
│     └──► Container cleanup                                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Entrypoint Scripts

Each container has an entrypoint script that:

```bash
#!/bin/bash
# entrypoint.sh

# Source ROS setup
source /opt/ros/noetic/setup.bash
source /app/catkin_ws/devel/setup.bash

# Wait for ROS master
until rostopic list > /dev/null 2>&1; do
    echo "Waiting for ROS master..."
    sleep 1
done

# Execute the main command
exec "$@"
```

## Building Containers

```bash
# Build all services
docker-compose build

# Build specific service
docker-compose build perception

# Build with no cache
docker-compose build --no-cache
```

## Running Containers

```bash
# Start all services
docker-compose up -d

# Start specific services
docker-compose up -d environment perception

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

## Dependency Management

Services are started in order based on dependencies:

```
environment
    ↓
perception ←── ground_station
    ↓
vehicle_planning
    ↓
sim_control
```

## Benefits of Docker Architecture

1. **Isolation**: Each component runs in its own environment
2. **Modularity**: Easy to swap components with alternate implementations
3. **Portability**: Consistent behavior across different host systems
4. **Dependency Management**: No conflicts between component dependencies
5. **Scalability**: Easy to scale specific services
6. **Reproducibility**: Consistent simulation environment

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| GPU not detected | Install nvidia-docker2, check runtime configuration |
| ROS communication failure | Verify network configuration, check ROS_MASTER_URI |
| Container won't start | Check logs with `docker-compose logs <service>` |
| Permission denied | Check volume mount permissions |

### Debug Commands

```bash
# Check container status
docker-compose ps

# Enter container shell
docker-compose exec perception /bin/bash

# Check ROS topics inside container
docker-compose exec vehicle_planning rostopic list

# View container resources
docker stats
```

---

*For detailed Docker setup instructions, refer to the installation guide in the doc folder.*
