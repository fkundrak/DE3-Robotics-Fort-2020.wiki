Inverse kinematics (IK) is a method that converts coordinates from the task space to the joint space. It takes the desired pose of the end effector relative to the base frame and the links geometry and then computes a set of joint angles which could be used to achieve the desired pose of the end effector of the robot. However, when implementing IK, a new problem can arise, known as redundancy.

To implement IK, an in-built ROS service was used in `baxter_robot/FortFinal3.py`:
```
from baxter_core_msgs.srv import (SolvePositionIK, SolvePositionIKRequest)
```

This IK solver returns a set of joint angles that will get the robot arm to the desired Cartesian coordinate and orientation. If the pose is unreachable, it will return an ‘invalid state’. The ROS service uses a number of seeding strategies to find a solution. The default seeding strategy was used, which finds the first solution within the possible methods.