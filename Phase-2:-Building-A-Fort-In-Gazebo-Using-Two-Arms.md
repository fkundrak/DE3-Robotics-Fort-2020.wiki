### Summary

The third milestone consisted in building the fort using the simulation software Gazebo, by using both arms simultaneously. The goal was to place two bricks at the same time to reduce the time taken by the robot to build the fort.

### Video

[![Click to watch](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/thumb_GSingle.png)](https://www.youtube.com/watch?v=B7igjoCfPtI)

### Pseudo code

![Flowchart detailing the pseudo code](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/2arm_flowchart.PNG)

### Executing the code

Launch DE NIRO in Gazebo:
```
$ roslaunch baxter_gazebo baxter_world.launch
```
In a new terminal, run the script (replacing 'phase_2 directory' with the folder containing the file):
```
$ cd ~/phase_2 directory
$ python phase_2.py
```