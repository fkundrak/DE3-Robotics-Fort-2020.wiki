The gripper's width will probably need to be adjusted in order to be able to pick up the bricks. To do this, the `left_end_effector.urdf.xacro` and `right_end_effector.urdf.xacro` files need to be edited to change the gripper width to 5. \
This can be done in the following way:

```xml
<?xml version="1.0" ?>
<robot name="right_end_effector" xmlns:xacro="http://www.ros.org/wiki/xacro">
  <xacro:include filename="$(find rethink_ee_description)/urdf/electric_gripper/rethink_electric_gripper.xacro" />
  <xacro:rethink_electric_gripper side="right"
                                  l_finger="extended_narrow"
                                  l_finger_slot="5"
                                  l_finger_tip="half_round_tip"
                                  l_finger_grasp="inner"
                                  r_finger="extended_narrow"
                                  r_finger_slot="5"
                                  r_finger_tip="half_round_tip"
                                  r_finger_grasp="inner"/>
</robot>
```