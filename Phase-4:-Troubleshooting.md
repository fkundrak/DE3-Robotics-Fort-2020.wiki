When running the code with two arms moving at the same time, the Gazebo model worked effectively. However, when run on the real robot DE NIRO pushed some bricks after placing them and the rest of the bricks were not placing correctly. This was due to DE NIRO's automatic self-collision detection, which would move the arms away from their desired position if they got too close to each other.

A delay of 15 seconds was added to the right arm of the robot. This was enough time for the left arm to have picked and placed a brick before the right arm attempted to pick the right brick. This can be found in line #, inside the right arm function, in `FortFinal3.py`:
```python
    def full_r ():
        time.sleep(15)
```

This worked effectively to build the fort. However, it could have been improved by using a flagging system, whereby the code could detect one action had been completed before it started the next. This was not implemented due to the tight time constraints.