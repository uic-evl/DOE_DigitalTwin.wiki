# Digital Twin Experiments

As we investigate the creation of a VR digital twin, we are testing many different methods. Here, we keep track of what is possible across OS platforms (Windows, Linux, Mac) and XR platforms (Unity, Unreal, Omniverse). 

**A blank field indicates an untested case.**

## Phase 1: Machine Set-Up

First, we need at least one machine of each OS that is capable of everything listed here. 

|               |Windows 11             |Windows 10|Ubuntu|Mac   |
|---------------|-----------------------|----------|------|------|
|Run Unity      |&#x2705;|&#x2705;|&#x2705;|      |
|Run Unreal     |&#x2705;| &#x2705;|&#x2705;|
|Run Omniverse  |&#x2705;|&#x2705;|      |      |
|Supports VR/AR |&#x2705;|&#x2705;|      |      |
|Connect to Wifi|&#x2705;|&#x2705;|&#x2705;|      |

### Ongoing in this Phase
* Is XR development supported on Linux?
* Do we have a Linux/Mac machine powerful enough to run Unreal and/or XR development apps?

## Phase 2: Communication

Next, there are a handful of communication steps that must be satisfied for this system to work. 

|               |Windows 11            |Windows 10|Ubuntu|Mac   |
|---------------|----------------------|----------|------|------|
|Robot to machine|&#x2705;|&#x2705;|&#x2705;|      |
|Robot to machine ROS2|❌|&#x2705;|&#x2705;|      |
|Machine ROS2 to XR app|&#x2705;|&#x2705;|&#x2705;|      |
|Robot to XR app|❌|&#x2705;|&#x2705;|      |

### Notes
* Running ROS2 in Windows 11 requires WSL. ROS2 in WSL is unable to communicate with external hardware (aka, the robots). Simulation works. 
* We have only achieved connection to the robots on our own wifi network, supplied by a minirouter. 

### Ongoing in this Phase
* How does ROS2 networking work on Mac?

## Phase 3: Digital Twin

Once all of the basic communication infrastructure has been affirmed, we need to make sure we can actually visualize/simulate the robots in our VR app of choice. This step begins to incorporate broader considerations, such as deciding between direct models of the robot, or abstracted representations. 

As we handle increasingly sophisticated robots, this step will include familiarizing ourselves with increasingly complex sensors and input data. 

### 3A: Mirroring (Bot -> XR App)
|               |Windows 11           |Windows 10|Ubuntu|Mac   |
|---------------|---------------------|----------|------|------|
|Unity          |                     | [Sample Scene](https://github.com/uic-evl/digital-twin/tree/main/Unity_Sample_Win10/DigitalTwin)|      |      |
|Unreal         |                     |          |      |      |
|Omniverse      |                     |          |      |      |
### 3B: Control (XR App -> Bot)
|               |Windows 11           |Windows 10|Ubuntu|Mac   |
|---------------|---------------------|----------|------|------|
|Unity          |                     |          |      |      |
|Unreal         |                     |          |      |      |
|Omniverse      |                     |          |      |      |

### Notes
* We are focusing our efforts here on the iRobot Create3s, as they are the hardware available in the EVL. 

### Ongoing in this Phase
* Are we able to share virtual world coordinates between XR App and the ROS2 Create3 simulator(gazebo)?

## 4: VAM-HRI

Once we are able to create a reasonable sophisticated digital twin of a given robot, we can begin to develop XR applications for human-robot interaction. 


|               |Windows 11           |Windows 10|Ubuntu|Mac   |
|---------------|---------------------|----------|------|------|
|Unity          |                     |          |      |      |
|Unreal         |                     |          |      |      |
|Omniverse      |                     |          |      |      |

