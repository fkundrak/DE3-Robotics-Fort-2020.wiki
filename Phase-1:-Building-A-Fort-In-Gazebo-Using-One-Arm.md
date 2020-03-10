### Summary

The first milestone consisted of building the fort using the simulation software Gazebo. For this phase, the fort was built by placing each brick in series, rather than using both arms to place two bricks at the same time.

### Video

[![Click to watch](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/thumb_GSingle.png)](https://www.youtube.com/watch?v=B7igjoCfPtI)

### Pseudo code

![Flowchart detailing the pseudo code](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/1arm_flowchart.PNG)

### Executing the code

Launch DE NIRO in Gazebo:
```
$ roslaunch baxter_gazebo baxter_world.launch
```
In a new terminal, run the script (replacing 'phase_1 directory' with the folder containing the file):
```
$ cd ~/phase_1 directory
$ python phase_1.py
```