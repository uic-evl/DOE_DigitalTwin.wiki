**This page is a work in progress!**

When setting up `mycobot_ros2` on a new computer, you will need to install the following: 
* `sudo apt install ros-humble-joint-state-publisher`
* `sudo apt install ros-humble-joint-state-publisher-gui`
* `sudo apt install ros-humble-xacro`

If using ROS2 in WSL, you'll need to:
1. Update Windows graphics drivers
2. Add the following lines to your `.bashrc`
```
export LIBGL_ALWAYS_INDIRECT=1
export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0
```
3. Install [XLaunch](https://sourceforge.net/projects/vcxsrv/)
4. `sudo apt update && sudo apt upgrade`
5. In powershell, `wsl --shutdown`
6. Launch the Windows xserver and check Acess Displays