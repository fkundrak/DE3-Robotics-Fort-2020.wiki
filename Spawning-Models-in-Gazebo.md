To spawn models in Gazebo, the SpawnModel and DeleteModel functions are imported:
```python
from gazebo_msgs.srv import (SpawnModel, DeleteModel)
```
### Example

As an example, the function `load_gazebo_models_table_only` is used to spawn the models of the three tables into the simulation. As seen below, the position is based on where the origin of the tables is located in reference to the frame 'world'.
```python
def load_gazebo_models_table_only(table_pose=Pose(position=Point(x=0.8, y=0.0, z=0.0)), # Location of the origin
                       table_reference_frame="world", # Reference frame
                       rtable_pose=Pose(position=Point(x=0.8, y=-0.675, z=0.0)),
                       rtable_reference_frame="world",
                       ltable_pose=Pose(position=Point(x=0.8, y=1.075 z=0.0)),
                       ltable_reference_frame="world"):
```
To then load the three table SDF model files:
```python
    # Load Table SDF
    table_xml = ''
    with open ("models/cafe_table/model.sdf", "r") as table_file:
        table_xml=table_file.read().replace('\n', '')

    # Spawn Table SDF
    rospy.wait_for_service('/gazebo/spawn_sdf_model')
    try:
        spawn_sdf = rospy.ServiceProxy('/gazebo/spawn_sdf_model', SpawnModel)
        resp_sdf = spawn_sdf("cafe_table", table_xml, "/",
                             table_pose, table_reference_frame)
    except rospy.ServiceException, e:
        rospy.logerr("Spawn SDF service call failed: {0}".format(e))

    # Load Table SDF
    ltable_xml = ''
    with open ("models/side_table/model.sdf", "r") as ltable_file:
        ltable_xml=ltable_file.read().replace('\n', '')

    # Spawn Table SDF
    rospy.wait_for_service('/gazebo/spawn_sdf_model')
    try:
        spawn_sdf = rospy.ServiceProxy('/gazebo/spawn_sdf_model', SpawnModel)
        resp_sdf = spawn_sdf("ltable", ltable_xml, "/",
                             ltable_pose, ltable_reference_frame)
    except rospy.ServiceException, e:
        rospy.logerr("Spawn SDF service call failed: {0}".format(e))

    # Load Table SDF
    rtable_xml = ''
    with open ("models/side_table/model.sdf", "r") as rtable_file:
        rtable_xml=rtable_file.read().replace('\n', '')

    # Spawn Table SDF
    rospy.wait_for_service('/gazebo/spawn_sdf_model')
    try:
        spawn_sdf = rospy.ServiceProxy('/gazebo/spawn_sdf_model', SpawnModel)
        resp_sdf = spawn_sdf("rtable", rtable_xml, "/",
                             rtable_pose, rtable_reference_frame)
    except rospy.ServiceException, e:
        rospy.logerr("Spawn SDF service call failed: {0}".format(e))
```

### Multiple models

As Gazebo cannot spawn multiple models with the same name, this is a problem when spawning bricks. Because they use the same SDF file, it would not make sense to give each brick a separate `gazebo_load_models` function. Therefore, each brick is given a `brickid` which is the input of the `load_rbrick`, `load_lbrick`, `load_rbrickv` and `load_lbrickv` functions. The `brickid` is obtained in the loop in the `main()` function when these load functions are called.

This is how the function is called in the for loop:
```python
load_rbrick(rdata[ri][0])
```
And here, we can see the arguments of the `load_rbrick` function, which takes in this generated id:
```python
def load_rbrick(brickid,brick_pose=Pose(position=Point(x=0.5897, y=-0.7, z=0.82)),brick_reference_frame="world"):
```
Note that there are four different brick spawning functions (`load_rbrick`, `load_lbrick`, `load_rbrickv` and `load_lbrickv`) due to differences in SDF models for the vertical and horizontal bricks and differences in position for the right and left bricks