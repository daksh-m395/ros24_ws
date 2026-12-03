# ROS 2 Workspace – Publisher and Subscriber

## Overview

This repository contains a ROS 2 Python package demonstrating communication between Publisher and Subscriber nodes using ROS 2 topics.

## Package Information

| Parameter | Details |
|---|---|
| Workspace | `ros24_ws` |
| Package | `my_py_pkg` |
| Language | Python |
| ROS 2 Distribution | Humble |

## Nodes

### 1. Publisher Node (`my_py_node.py`)

- Creates a ROS 2 publisher.
- Publishes messages to a specified ROS 2 topic.
- Demonstrates how a node sends data using the publisher mechanism.

### 2. Subscriber Node (`my_sub_node.py`)

- Creates a ROS 2 subscriber.
- Subscribes to the topic used by the publisher.
- Receives and displays messages published by the publisher node.

## Topic and Message Type

| Parameter | Details |
|---|---|
| Topic Name | To be identified |
| Message Type | To be identified |
| Publisher Node | `my_py_node` |
| Subscriber Node | `my_sub_node` |

## Prerequisites

Make sure the following are installed:

- Ubuntu 22.04
- ROS 2 Humble
- Python 3
- Colcon build tools

## Build Instructions

Navigate to the workspace:

```bash
cd ~/ros24_ws
```

Source ROS 2 Humble:

```bash
source /opt/ros/humble/setup.bash
```

Build the workspace:

```bash
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

## Run Instructions

Open two separate terminals.

### Terminal 1 – Run Publisher

```bash
source /opt/ros/humble/setup.bash
source ~/ros24_ws/install/setup.bash
ros2 run my_py_pkg my_py_node
```

### Terminal 2 – Run Subscriber

```bash
source /opt/ros/humble/setup.bash
source ~/ros24_ws/install/setup.bash
ros2 run my_py_pkg my_sub_node
```

## Verify Topic Communication

Use the following commands to inspect ROS 2 topic communication.

**List all active topics:**

```bash
ros2 topic list
```

**Get topic information:**

```bash
ros2 topic info /your_topic_name
```

**Display messages published on the topic:**

```bash
ros2 topic echo /your_topic_name
```

Replace `your_topic_name` with the actual topic name used in the nodes.

## Learning Outcomes

- Understanding ROS 2 Python packages.
- Creating Publisher and Subscriber nodes.
- Understanding ROS 2 topics and message types.
- Establishing communication between multiple ROS 2 nodes.
- Building and running ROS 2 packages using Colcon.

## Author

**Daksh**

