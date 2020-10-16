While the `PinnedThread` can act as a `Thread` drop-in replacement, modern threading use-cases usually deal with thread pools for computation resources allocation. The `needle-concurrent` module provides various affinity aware implementations for both `ThreadFactory` and `ExecutorService` in order to further make affinity control integration seamless.

## Pinned Thread Factories

The `PinnedThreadFactory` interface set the lower-bound for `newThread` methods to `PinnedThread`, implying affinity-aware implementations
for a both `ThreadFactory` and `ForkJoinPool.ForkJoinWorkerThreadFactory`.

#### Fixed Affinity Thread Factory

A simple `PinnedThreadFactory` implementation, `FixedAffinityPinnedThreadFactory` ensures all threads created under his rule share the same affinity setting.  

```java
AffinityDescriptor descriptor = AffinityDescriptor.from(1L);
PinnedThreadFactory factory = new FixedAffinityPinnedThreadFactory(descriptor);
ExecutorService executor = Executores.newFixedThreadPool(2,factory);
executor.submit(() -> { System.out.printf("Factory thread affinity - '%s'%n",  Pinned.current().affinity()); });
```
Once created, neither the factory nor its managed threads affinity cannot be altered externally.

#### Governed Affinity Thread Factory

In scenarios where it's required to modify the affinity of threads managed by a factory (both live and future ones), `GoverenedAffinityPinnedThreadFactory` provides the means of doing so by adding the `alter` method:  

```java
PinnedThreadFactory factory = new GovernedAffinityPinnedThreadFactory();
ExecutorService executor = Executores.newFixedThreadPool(3,factory);
executor.submit(() -> { System.out.printf("Factory thread affinity - '%s'%n",  Pinned.current().affinity()); });
AffinityDescriptory descriptor = AffinityDescriptor.from(2L);
factory.alter(descriptor,true);
executor.submit(() -> { System.out.printf("Factory thread affinity - '%s'%n",  Pinned.current().affinity()); });
```

## Pinned Thread Executors

#### ScheduledPinnedThreadPoolExecutor

#### PinnedThreadPoolExecutor

#### PinnedForkJoinPool
