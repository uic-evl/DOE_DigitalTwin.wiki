# Development Progress for each potential configuration

![Current Configurations](https://github.com/uic-evl/DOE_DigitalTwin/blob/restructure/wiki_images/configs.png)

Across our three main configurations, we want to test the possible combinations of communication and operating system. This page keeps track of what works, what doesn't, and what has yet to be tested. 

> [!NOTE]  
> A blank field indicates an untested case.

## Configuration 1: Omniverse-Only 

|               |Windows Simple |Windows VR|Ubuntu Simple|Ubuntu VR|
|---------------|-----------|----------|------|------|
|ZMQ            | Works     | Works (uses Live Sync for Sim-UI communication)    |      |      |
|RabbitMQ       |           |          |      |      |
|ROS            |           |          |Works      |      |


## Configuration 2: Omniverse-Unity 

|               |Windows Simple |Windows VR|Ubuntu Simple|Ubuntu VR|
|---------------|-----------|----------|------|------|
|ZMQ            |[Sample Scenes](https://github.com/uic-evl/DOE_DigitalTwin/tree/restructure/Unity/Windows/DT_Simple/Assets/Scenes/Omniverse_Unity)          |[Demo Scene](https://github.com/uic-evl/DOE_DigitalTwin/blob/restructure/Unity/Windows/DT_VR/VR/Assets/Scenes/robotics_demo.unity)          |      |      |
|RabbitMQ       |           |          |      |      |
|ROS            |           |          |      |      |

## Configuration 3: Unity-Only

|               |Windows Simple |Windows VR|Ubuntu Simple|Ubuntu VR|
|---------------|-----------|----------|------|------|
|ZMQ            |[Sample Scenes](https://github.com/uic-evl/DOE_DigitalTwin/tree/restructure/Unity/Windows/DT_Simple/Assets/Scenes/Unity_Only)          |          |      |      |
|RabbitMQ       |           |          |      |      |
|ROS            |[Sample Scenes](https://github.com/uic-evl/DOE_DigitalTwin/tree/restructure/Unity/Windows/DT_Simple/Assets/Scenes/Unity_Only)          |          |[Sample Scenes](https://github.com/uic-evl/DOE_DigitalTwin/tree/restructure/Unity/Linux/DT_Simple/Assets/Scenes)  |      |

