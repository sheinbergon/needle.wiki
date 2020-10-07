While the `PinnedThread` can act as a `Thread` drop-in replacement, modern threading use-cases usually deal thread pools in order to allocate computation resources. The `needle-concurrent` module provides various affinity aware implementations for both `ThreadFactory` and `ExecutorService` in order to further make affinity control integration seamless.

## Pinned Thread Factories

#### PinnedThreadFactory

A supplement for a both `ThreadFactory` and `ForkJoinPool.ForkJoinWorkerThreadFactory`, this interface set the lower-bound for `newThread` methods to `PinnedThread`, forcing affinity-aware implementations. 

#### FixedAffinityPinnedThreadFactory

A simple `PinnedThreadFactory` implementation, `FixedAffinityPinnedThreadFactory` ensures all threads created under his rule share the same affinity setting.  
Once created, neither the factory nor its managed threads affinity cannot be altered externally.


```java
AffinityDescriptory descriptor = AffinityDescriptor.from(1L);
PinnedThreadFactory factory = new FixedAffinityPinnedThreadFactory(descriptor);
ExecutorService executor = Executores.newFixedThreadPool(2,factory);
executor.submit(() -> {});
```



#### GovernedAffinityPinnedThreadFactory

## Pinned Thread Executors

#### ScheduledPinnedThreadPoolExecutor

#### PinnedThreadPoolExecutor

#### PinnedForkJoinPool
