### Summary

As an initial 'pre-milestone' exercise to better our understanding of DE NIRO and Gazebo, we produced a code that we called 'Pick a Brick'. This very simple exercise consisted of getting DE NIRO to pick and place a brick with both arms on the simulation software Gazebo, and was based on an existing 'Simple Pick and Place Demo' that was provided to us. This code can be found in `/gazebo/PickABrick`.

### Video

[![Click to watch](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/thumb_PickABrick.png)](https://youtu.be/IlHupLtv3vs)

### Pseudo code

![Flowchart detailing the pseudo code](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/pickandplace_flowchart.PNG)

### Executing the code

Launch DE NIRO in Gazebo:
```
$ roslaunch baxter_gazebo baxter_world.launch
```
In a new terminal, run the script (replacing 'pickabrick directory' with the folder containing the file):
```
$ cd ~/pickabrick directory
$ python PickaBrick.py
```