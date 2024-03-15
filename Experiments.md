# Digital Twin Experiments

As we investigate the creation of a VR digital twin, we are testing many different methods. Here, we keep track of what is possible across OS platforms (Windows, Linux, Mac) and XR platforms (Unity, Unreal, Omniverse). 

**A blank field indicates an untested case.**

## Phase 1: Machine Set-Up

First, we need at least one machine of each OS that is capable of everything listed here. 

|               |Windows 11             |Windows 10|Ubuntu|Mac   |
|---------------|-----------------------|----------|------|------|
|Run Unity      |&#x2705;|&#x2705;|&#x2705;|      |
|Run Unreal     |&#x2705;| &#x2705;|      |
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

### Ongoing in this Phase
* Is XR development supported on Linux?
* Do we have a Linux/Mac machine powerful enough to run Unreal and/or XR development apps?

## Phase 3: Digital Twin
### 3A: Mirroring
|               |Windows 11           |Windows 10|Ubuntu|Mac   |
|---------------|---------------------|----------|------|------|
|Unity          |                     |          |      |      |
|Unreal         |                     |          |      |      |
|Omniverse      |                     |          |      |      |
### 3B: Control
|               |Windows 11           |Windows 10|Ubuntu|Mac   |
|---------------|---------------------|----------|------|------|
|Unity          |                     |          |      |      |
|Unreal         |                     |          |      |      |
|Omniverse      |                     |          |      |      |

## 4: VAM-HRI
|               |Windows 11           |Windows 10|Ubuntu|Mac   |
|---------------|---------------------|----------|------|------|
|Unity          |                     |          |      |      |
|Unreal         |                     |          |      |      |
|Omniverse      |                     |          |      |      |

