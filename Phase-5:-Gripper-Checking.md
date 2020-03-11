### Summary

The fifth milestone consisted of making a code capable of detecting whether a brick had been gripped or not. In the case of a negative answer, Baxter will attempt to grip the brick again.

### How it works

As part of the baxter_interface, there is a function within the gripper function called `_gripper.position`, which returns the distance between the grippers. We can then use this to determine whether a brick was gripped with a defined threshold. Under our test on Gazebo, when a brick is gripped correctly the gripper position is around 30, so in our code we have set a threshold of 20. The code is configured in a while loop with an index value. If the gripper position is higher than the threshold, it breaks the loop; and if not, the `pick()` code is run again immediately until the threshold is achieved.

### Executing the code
Launch DE NIRO in Gazebo:
```
$ roslaunch baxter_gazebo baxter_world.launch
```
Alternatively, set up DE NIRO using [our guide](https://github.com/fkundrak/DE3-Robotics-Fort-2020/wiki/Set-up-DE-NIRO). \
In a new terminal, run the script (replacing 'phase_5 directory' with the folder containing the file):
```
$ cd ~/phase_5 directory
$ python FortFinal3.py
```