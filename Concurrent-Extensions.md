While the `PinnedThread` can act as a `Thread` drop-in replacement, modern threading use-cases usually deal with thread pools for computation resources allocation. The `needle-concurrent` module provides various affinity aware facilities & factories, serving as drop-in replacements for their standard JVM concurrent counterparts, in order to further make affinity control integration seamless.

## Pinned Thread Factory

The `PinnedThreadFactory` interface set the lower-bound for `newThread` methods to `PinnedThread`, implying affinity-aware implementations
for a both `ThreadFactory` and `ForkJoinPool.ForkJoinWorkerThreadFactory`.

#### Fixed Affinity Thread Factory

A simple `PinnedThreadFactory` implementation, `FixedAffinityPinnedThreadFactory` ensures all threads created under his rule share the same affinity setting.  

```java
AffinityDescriptor descriptor = AffinityDescriptor.from(1L);
PinnedThreadFactory factory = new FixedAffinityPinnedThreadFactory(descriptor);
ExecutorService executor = Executors.newFixedThreadPool(2,factory);
executor.submit(() -> { System.out.printf("Factory thread affinity - '%s'%n",  Pinned.current().affinity()); });
```
Once created, neither the factory nor its managed threads affinity cannot be altered externally.

#### Governed Affinity Thread Factory

In scenarios where it's required to modify the affinity of threads managed by a factory (both live and future ones), `GoverenedAffinityPinnedThreadFactory` provides the means of doing so by adding the `alter` method:  

```java
PinnedThreadFactory factory = new GovernedAffinityPinnedThreadFactory();
ExecutorService executor = Executors.newFixedThreadPool(3,factory);
executor.submit(() -> { System.out.printf("Factory thread affinity - '%s'%n",  Pinned.current().affinity()); });
AffinityDescriptory descriptor = AffinityDescriptor.from(2L);
factory.alter(descriptor,true);
executor.submit(() -> { System.out.printf("Factory thread affinity - '%s'%n",  Pinned.current().affinity()); });
```

## Pinned Executors

Using one of the `PinnedThreadFactory` implementations mentioned earlier, you can create affinity-aware `ExecutorService` implementations: 

```java
// affinity aware singled threaded executor 
PinnedExecutors.newSinglePinnedThreadExecutor(factory);

// affinity aware pooled executor 
PinnedExecutors.newFixedPinnedThreadPool(2,factory);

// affinity aware singled threaded scheduled executor 
PinnedExecutors.newSinglePinnedThreadScheduledExecutor(factory);

// affinity aware pooled scheduled executor 
PinnedExecutors.newScheduledPinnedThreadPool(2,factory);

// affinity aware fork-join pooled executor
PinnedExecutors.newPinnedWorkStealingPool(2,factory);
```

These `ExecutorService` factories, unlike those provided by the Jvm `Executors`, enforce passing a `PinnedThreadFactory` implementation during inception.