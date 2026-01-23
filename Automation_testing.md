# AirTaxiSim Tests Folder Documentation

## Overview

The `tests` folder contains test suites for validating AirTaxiSim components. The testing framework supports unit tests, integration tests, and simulation-based validation to ensure correct functionality of the autonomous air taxi system.

## Test Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Test Architecture                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                    Unit Tests                             │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │  Vehicle    │  │  Planning   │  │   Perception    │   │  │
│   │  │   Tests     │  │   Tests     │  │     Tests       │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                 Integration Tests                         │  │
│   │  ┌─────────────────────────────────────────────────────┐ │  │
│   │  │  Component Communication • ROS Topic Validation      │ │  │
│   │  └─────────────────────────────────────────────────────┘ │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │               Simulation Tests (End-to-End)               │  │
│   │  ┌─────────────────────────────────────────────────────┐ │  │
│   │  │  Full Pipeline Validation • Scenario Testing         │ │  │
│   │  └─────────────────────────────────────────────────────┘ │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Test Categories

### 1. Unit Tests

Tests for individual components in isolation:

```
tests/
├── unit/
│   ├── test_vehicle_model.py
│   ├── test_path_planner.py
│   ├── test_perception.py
│   ├── test_controller.py
│   └── test_configuration.py
```

#### Vehicle Model Tests

```python
# test_vehicle_model.py
import unittest
import numpy as np

class TestVehicleModel(unittest.TestCase):
    
    def setUp(self):
        """Initialize vehicle model for testing"""
        self.vehicle = JAXGUAMVehicle()
        
    def test_initialization(self):
        """Test vehicle initializes with correct default state"""
        state = self.vehicle.get_state()
        self.assertEqual(state['mode'], 'IDLE')
        np.testing.assert_array_equal(state['position'], [0, 0, 0])
        
    def test_hover(self):
        """Test hover mode maintains position"""
        self.vehicle.set_mode('HOVER')
        initial_pos = self.vehicle.get_position()
        
        # Simulate 10 seconds
        for _ in range(1000):
            self.vehicle.step(0.01)
            
        final_pos = self.vehicle.get_position()
        np.testing.assert_array_almost_equal(initial_pos, final_pos, decimal=1)
        
    def test_trajectory_following(self):
        """Test vehicle follows commanded trajectory"""
        waypoints = [[0, 0, 10], [10, 0, 10], [10, 10, 10]]
        self.vehicle.set_waypoints(waypoints)
        
        # Run simulation
        for _ in range(5000):
            self.vehicle.step(0.01)
            
        final_pos = self.vehicle.get_position()
        np.testing.assert_array_almost_equal(final_pos, waypoints[-1], decimal=0.5)
```

#### Path Planner Tests

```python
# test_path_planner.py
import unittest
import numpy as np

class TestAStarPlanner(unittest.TestCase):
    
    def setUp(self):
        """Initialize planner and test environment"""
        self.planner = AStarPlanner(grid_resolution=1.0)
        self.occupancy_grid = np.zeros((100, 100, 100))
        
    def test_empty_environment(self):
        """Test planning in obstacle-free environment"""
        start = (0, 0, 50)
        goal = (50, 50, 50)
        
        path = self.planner.plan(start, goal, self.occupancy_grid)
        
        self.assertIsNotNone(path)
        self.assertEqual(path[0], start)
        self.assertLess(np.linalg.norm(np.array(path[-1]) - np.array(goal)), 2.0)
        
    def test_obstacle_avoidance(self):
        """Test path avoids obstacles"""
        # Add obstacle wall
        self.occupancy_grid[25:30, :, 40:60] = 1
        
        start = (0, 50, 50)
        goal = (50, 50, 50)
        
        path = self.planner.plan(start, goal, self.occupancy_grid)
        
        self.assertIsNotNone(path)
        # Verify path doesn't pass through obstacle
        for point in path:
            self.assertEqual(self.occupancy_grid[int(point[0]), int(point[1]), int(point[2])], 0)
            
    def test_no_path_exists(self):
        """Test behavior when no path exists"""
        # Completely block the path
        self.occupancy_grid[25:26, :, :] = 1
        
        start = (0, 50, 50)
        goal = (50, 50, 50)
        
        path = self.planner.plan(start, goal, self.occupancy_grid)
        
        self.assertIsNone(path)
```

#### Perception Tests

```python
# test_perception.py
import unittest
import numpy as np

class TestYOLOv5Detector(unittest.TestCase):
    
    def setUp(self):
        """Initialize detector"""
        self.detector = YOLOv5Detector(model='yolov5s', confidence=0.5)
        
    def test_detection_format(self):
        """Test detection output format"""
        # Create test image
        test_image = np.zeros((640, 640, 3), dtype=np.uint8)
        
        detections = self.detector.detect(test_image)
        
        self.assertIsInstance(detections, list)
        for det in detections:
            self.assertIn('class', det)
            self.assertIn('confidence', det)
            self.assertIn('bbox', det)
            
    def test_confidence_threshold(self):
        """Test confidence filtering"""
        self.detector.confidence_threshold = 0.9
        test_image = self.load_test_image('low_confidence_objects.png')
        
        detections = self.detector.detect(test_image)
        
        for det in detections:
            self.assertGreaterEqual(det['confidence'], 0.9)
```

### 2. Integration Tests

Tests for component interactions:

```
tests/
├── integration/
│   ├── test_ros_communication.py
│   ├── test_vehicle_planner_integration.py
│   ├── test_perception_planner_integration.py
│   └── test_docker_services.py
```

#### ROS Communication Tests

```python
# test_ros_communication.py
import unittest
import rospy
from geometry_msgs.msg import PoseStamped

class TestROSCommunication(unittest.TestCase):
    
    @classmethod
    def setUpClass(cls):
        """Initialize ROS node for testing"""
        rospy.init_node('test_ros_communication')
        
    def test_topic_publication(self):
        """Test that topics are published correctly"""
        received_msgs = []
        
        def callback(msg):
            received_msgs.append(msg)
            
        sub = rospy.Subscriber('/vehicle/pose', PoseStamped, callback)
        pub = rospy.Publisher('/vehicle/pose', PoseStamped, queue_size=1)
        
        # Wait for connection
        rospy.sleep(1.0)
        
        # Publish test message
        msg = PoseStamped()
        msg.pose.position.x = 10.0
        pub.publish(msg)
        
        # Wait for message
        rospy.sleep(0.5)
        
        self.assertEqual(len(received_msgs), 1)
        self.assertEqual(received_msgs[0].pose.position.x, 10.0)
```

### 3. Simulation Tests

End-to-end validation with full simulation:

```
tests/
├── simulation/
│   ├── test_landing_scenario.py
│   ├── test_obstacle_avoidance.py
│   ├── test_multi_vehicle.py
│   └── test_emergency_landing.py
```

#### Landing Scenario Test

```python
# test_landing_scenario.py
import unittest
from airtaxisim import Simulator

class TestLandingScenario(unittest.TestCase):
    
    def setUp(self):
        """Initialize simulator with landing configuration"""
        self.sim = Simulator(config='configs/test_landing.yml')
        
    def test_successful_landing(self):
        """Test vehicle successfully lands on vertipad"""
        result = self.sim.run(timeout=120)
        
        self.assertTrue(result.success)
        self.assertLess(result.landing_accuracy, 2.0)  # Within 2m of target
        self.assertLess(result.landing_velocity, 1.0)   # Landing speed < 1 m/s
        
    def test_landing_timeout(self):
        """Test simulation terminates on timeout"""
        result = self.sim.run(timeout=10)  # Very short timeout
        
        self.assertFalse(result.success)
        self.assertEqual(result.failure_reason, 'TIMEOUT')
        
    def tearDown(self):
        """Cleanup simulator"""
        self.sim.shutdown()
```

## Test Configuration

### pytest Configuration (pytest.ini)

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = -v --tb=short
markers =
    unit: Unit tests
    integration: Integration tests
    simulation: Full simulation tests
    slow: Tests that take a long time
```

### Test Dependencies (requirements-test.txt)

```
pytest>=7.0.0
pytest-cov>=4.0.0
pytest-ros>=0.1.0
numpy>=1.21.0
opencv-python>=4.5.0
mock>=4.0.0
```

## Running Tests

### All Tests

```bash
# Run all tests
pytest tests/

# Run with coverage
pytest tests/ --cov=airtaxisim --cov-report=html
```

### Specific Categories

```bash
# Unit tests only
pytest tests/unit/ -v

# Integration tests only
pytest tests/integration/ -v

# Simulation tests only
pytest tests/simulation/ -v

# Tests by marker
pytest -m "unit" -v
pytest -m "not slow" -v
```

### Specific Test Files

```bash
# Run specific test file
pytest tests/unit/test_vehicle_model.py -v

# Run specific test function
pytest tests/unit/test_vehicle_model.py::TestVehicleModel::test_hover -v
```

## Test Fixtures

### Common Fixtures (conftest.py)

```python
# conftest.py
import pytest
import numpy as np

@pytest.fixture
def empty_occupancy_grid():
    """Provide empty 3D occupancy grid"""
    return np.zeros((100, 100, 100), dtype=np.uint8)

@pytest.fixture
def sample_waypoints():
    """Provide sample waypoint sequence"""
    return [
        [0, 0, 50],
        [25, 25, 50],
        [50, 50, 50],
        [75, 75, 50],
        [100, 100, 50]
    ]

@pytest.fixture
def test_image():
    """Provide sample test image"""
    return np.random.randint(0, 255, (640, 640, 3), dtype=np.uint8)

@pytest.fixture(scope='session')
def ros_node():
    """Initialize ROS node for session"""
    import rospy
    rospy.init_node('test_node', anonymous=True)
    yield
    rospy.signal_shutdown('Test complete')
```

## Continuous Integration

### GitHub Actions Workflow

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-20.04
    steps:
      - uses: actions/checkout@v2
      
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.8'
          
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install -r requirements-test.txt
          
      - name: Run unit tests
        run: pytest tests/unit/ -v --cov=airtaxisim
        
  integration-tests:
    runs-on: ubuntu-20.04
    needs: unit-tests
    steps:
      - uses: actions/checkout@v2
      
      - name: Build Docker containers
        run: docker-compose build
        
      - name: Run integration tests
        run: pytest tests/integration/ -v
```

## Test Data

### Test Data Location

```
tests/
├── data/
│   ├── images/
│   │   ├── vertipad_test.png
│   │   └── obstacle_test.png
│   ├── pointclouds/
│   │   ├── sample_lidar.pcd
│   │   └── clustered_scene.pcd
│   ├── trajectories/
│   │   └── reference_path.bag
│   └── configs/
│       ├── test_landing.yml
│       └── test_obstacle.yml
```

## Test Best Practices

1. **Isolation**: Each test should be independent
2. **Determinism**: Use fixed random seeds for reproducibility
3. **Speed**: Keep unit tests fast (<1s each)
4. **Coverage**: Aim for >80% code coverage
5. **Documentation**: Document test purpose and expected behavior

---

*The test suite ensures reliability and correctness of all AirTaxiSim components.*
