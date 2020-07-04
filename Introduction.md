Corrosion provides a feature rich, unopinionated interface to core affinity (aka "CPU pinning").

Built on top of [JNA](https://github.com/java-native-access/jna), this library utilizes the underlying OS scheduling facilities in order to assign selected threads to utilize specific CPU cores.

## Motivation
Similar to other affinity frameworks such as [Java-Thread-Affinity](https://github.com/OpenHFT/Java-Thread-Affinity) by OpenHFT or [CoralThreads](http://www.coralblocks.com/index.php/coralthreads-straight-to-the-point/) by CorrelBlocks, this library was written in order to address the needs of HFT platforms.

Differing from the above mentioned libraries, corrosion focuses on flexibility and extensibility, and aims to help the developer better divide compute resources between critical and non-critical application paths, with ease of use and integration in mind.

## Feature Overview

 - Linux/Windows OS support
 - `Corroded` - an affinity aware drop-in replacements for a java `Thread`
	 - Externally controlled affinity outside of its execution scope is supported.
	 - Minimal integration support is also available by calling `Corrosion.get()` and `Corrosion.set()` methods from within the execution scope of the `Thread`. 
 - Java concurrent extensions:
	 - `FixedAffinityCorrodedFactory` - A `ThreadFactory` implementation generating spawning new threads with a specified affinity.
	 - `GovernedAffinityCorrodedFactory`- Much like `FixedAffinityCorrodedFactory`, with the added ability of altering the affinity of  all threads (live and future) governed by this factory beyond its creation.
	 - `CorrodedPoolExecutor` and `ScheduledCorrodedPoolExecutor` - Shorthand factories to affinity aware executors.

## Roadmap

 - Kotlin integration extension
 - RxJava integration extension
 - Affinity lock support
 - MacOS support
 - Web-based affinity reporting/control
 - Akka integration extension
 - Vert.X integration extension