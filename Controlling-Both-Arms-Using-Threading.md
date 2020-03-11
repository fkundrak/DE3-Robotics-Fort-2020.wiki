Controlling both arms using threading was implemented in order to speed up the fort building process. Multithreading was applied because of its simplicity to implement – this utilises the CPU to concurrently provide multiple threads of execution (two in our case). In order to achieve this, two separate functions were written to run pick and place for either arms. Aside from separating the left and right functions, there are no other changes to the codes.

The definition of the `ArmThread` class:
```python
class ArmThread(threading.Thread):
    def __init__(self, threadID, arm_name):
        super(ArmThread, self).__init__() # Initialise threads
        # threading.Thread.__init__(self)
        self.threadID = threadID # Two threads will be running, IDs are 1 and 2
        self.arm_name = arm_name # One thread per arm

    def run(self): # Run both arms
        if self.arm_name == "l":
            full_l() # Run left arm
        if self.arm_name == "r":
            full_r() # Run right arm
        else:
            print("error")
```

The call to `ArmThread` within main():
```python
thread1 = ArmThread(1, "l") # Initialise threads
thread2 = ArmThread(2, "r")

thread1.start() # Start both threads
thread2.start()
```