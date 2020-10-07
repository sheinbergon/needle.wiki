While the `PinnedThread` can act as a `Thread` drop-in replacement, modern threading use-cases usually deal thread pools in order to allocate computation resources. The `needle-concurrent` module provides various affinity aware implementations for both `ThreadFactory` and `ExecutorService` in order to further make affinity control integration seamless.

## Pinned Thread Factories

#### PinnedThreadFactory

#### FixedAffinityPinnedThreadFactory

#### GovernedAffinityPinnedThreadFactory

## Pinned Thread Executors

#### ScheduledPinnedThreadPoolExecutor

#### PinnedThreadPoolExecutor

#### PinnedForkJoinPool
