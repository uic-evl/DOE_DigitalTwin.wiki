# Adding an End Effector (in progress)

Ideally, this is a modular process to add any end effector to a robot in Omni. `vr_input` should work the same at the end of end effector setup.

## Steps

### 1. Find URDF with Desired End Effector (EE) and/or Isolate EE

#### a. If the URDF File is an Entire Robot + URDF, Follow These Steps:

1. Import URDF
2. File -> Save Flattened As...
3. Close Omni and reopen the flattened file

4. Create Parent Xform for the EE (probably optional)
5. Ensure that Parent Xform is located at `<0,0,0>` and has a rotation of `(0,0,0)`
6. Save as USD -> File -> Save Flattened As...

### 2. From the EE USD File Create: URDF and .yaml Files

1. How-to Info for creating a robot description (.ymal) file can be found [In steps 3 under Isaac Sim](https://github.com/uic-evl/digital-twin/wiki/Simple-Digital-Twin-in-Omniverse-and-Unreal-Engine-5).

2. To get the URDF file Windows -> Click extensions (should show a white check) then search "Usd to urdf exporter" enable it.
3. On the top left the exporter should appear. click it and add the path of the USD you are working in and desired location for the urdf file. then click export.

### 3. Import EE USD into Desired USD File and Format

1. Drag and drop in the scene
2. Orientate and translate as needed
3. File -> Save Flattened As...

### 4. Connect the EE to the Robot Body

- *(Details to be added)*

### 5. Edit `vr_input` Script to Maintain Functionality

- *(Details to be added)*

### 6. Add Functionality to Script in GitHub Called: `end_effector_control`

Currently only for MyArm300pi

1. Connect end effector to myarm and any cords as needed
2. Open MyBlocky and locate EE action block

    - Example: there will be something that says something along the lines of "gripper pick any command", it doesn't really matter

3. Drag EE action block into the editor and add to the connection block
4. Change the tab to see corresponding Python code
5. Document the descriptions, functions, imports, and different modes of the block code in the table below for easy reference
6. Repeat steps 2 - 5 as many times as you are willing for the EE you are using

## EE py Commands for Ease of Use

| EE Name | Functions | Imports | Different Modes |
|-------------------|-----------|---------|-----------------|
| myCobot_gripper_ag | mc = MyArm('/dev/ttyAMA0', 115200) | From `pymycobot.myarm` import `MyArm` | Gripper type:<br>1. Adapt grip<br>2. 5 finger hand<br>3. // gripper<br>4. Flex grip |
|                   | mc.set_gripper_state(state, speed, gripper type) |See above | State:<br>Open - 0<br>Close - 1<br>Release - 254 |
|                   | mc.get_gripper_value(1) |see above |Sets gripper type, see information in second row |
|                   | mc.set_gripper_value(arm rotation, speed, gripper type) |See above | Arm rotation range:<br>[0, 100]<br>Speed Range:<br>[0, 100] |
|                   | mc.set_gripper_calibration() |See above |description TBA  |
|                   | mc.is_gripper_moving()? |See above |description TBA |
| Suction cup       | Function | import | Modes |

