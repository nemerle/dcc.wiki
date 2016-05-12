WIP

_Explain the new design based on Commands and Command queues_

Every decompiler operation should be encapsulated into a class deriving from ```Command```

The process of decompilation is guided by ```AutomatedPlanner```, which creates appropriate Command instances, and adds them 
to CommandQueue.

