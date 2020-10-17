No matter what's the scope of resource allocation you're trying to optimize, aside from dividing your own workloads between different CPU cores, you also need to ensure other tasks competing for the same computation resources will also abide by your affinity settings.

Just to clarify, imagine an 8 core machine, where you divide these 8 cores between 2 applications.
Nothing prevents the OS' internal tasks and processes from competing for computational resources with any of your applications, as these tend to run without any affinity setting set in place.

In order to address this issue, the concept of CPU Shielding was conceived - excluding a set of specified cores from native the OS scheduler, meaning no task would be scheduled on the shielded core set, aside from such tasks explicitly designated and set to run inside the shielded core-set. This is in turn, helps ensure tasks running inside the shielded core-set won't ever be interrupted by any task not explicitly permitted to do so.        

## Process Level Shielding


## JVM Thread Level Shielding