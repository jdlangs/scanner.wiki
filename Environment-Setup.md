# Assumptions

- The world origin will be room corner

# Tasks

- Move the table onto the floor
  - Table is 66 x 66 x 10 cm
  - 35 cm clearance from back and right walls
- Add 4 links and joints to the world link:
  - Back wall
  - Right wall
  - Floor
  - Conveyor (a box link in front of the robot table, running in the Y direction)
    - Make the origin (+1.1m, +0.3m, 0.0m) X,Y,Z relative to world
  - To make links different colors add to the `<visual>` tag:
```
<material name="Gray">
  <color rgba="0.5 0.5 0.5 1.0"/>
</material>
```

- Replace UR macro with ABB IRB120
  - Check you've clone the `abb_experimental` repository in your workspace
  - Install the ABB repository: `sudo apt install ros-kinetic-abb`
  - Replace the `ur_description` package with `abb_irb120_support`
  - Replace the UR xacro macro with `irb120_3_58_macro.xacro`
  - Change the macro call from `ur5_robot` to `abb_irb120_3_58` and remove the `joint_limited` argument
  - Base center is 22 cm forward from the table back edge, 33 cm left from the table right edge

- Use `roslaunch myworkcell_support urdf.launch` to check everything is in the right place.

- Generate new MoveIt Config package with new URDF and robot
  - `roslaunch moveit_setup_assistant setup_assistant.launch`
  - Select a new package name in your workspace: `abb_workcell_moveit_config`
  - IMPORTANT: The final steps in the create MoveIt package will use different joint names with this setup:
    - `joint_1`
    - `joint_2`
    - `joint_3`
    - `joint_4`
    - `joint_5`
    - `joint_6`
  - The `moveit_planning_execution.launch` file will have lots of changes from the exercise:
    - Rename `myworkcell_moveit_config` references to `abb_workcell_moveit_config` whereever you find them
    - Instead of the `<group>` where `sim` is false (i.e., unless sim) where the UR bringup is, use this:
```
  <group unless="$(arg sim)">
    <include file="$(find abb_irb120_support)/launch/robot_interface_download_irb120_3_58.launch" >
      <arg name="robot_ip" value="192.168.125.1"/>
    </include>
  </group>
```