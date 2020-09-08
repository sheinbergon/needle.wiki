Needle provides a feature rich, unopinionated interface to core affinity (aka "CPU pinning").

Built on top of [JNA](https://github.com/java-native-access/jna), this library utilizes the underlying OS scheduling facilities in order to assign selected threads to utilize specific CPU cores.

## Motivation

This library was written in order to address the needs of HFT platforms, similar to other affinity frameworks such as:

 - [Java-Thread-Affinity](https://github.com/OpenHFT/Java-Thread-Affinity) by OpenHFT 
 - [CoralThreads](http://www.coralblocks.com/index.php/coralthreads-straight-to-the-point/) by CorrelBlocks


Differing from the aforementioned libraries, _needle_ focuses on flexibility and extensibility, aiming to help the developer better divide compute resources between critical and non-critical application paths, with ease of use and integration in mind.

## Feature Overview

 - Linux/Windows OS support
 - Affinity aware drop-in replacements for a java thread, providing external control over a thread's affinity.
 - Minimal integration affinity control by calling `affinity` methods from within the execution scope of a standard thread. 
 - Java concurrent extensions, either in the form thread-factory implementation or affinity aware executors
 - Basic Kotlin support


## Roadmap

 - Kotlin integration extension
 - RxJava integration extension
 - Affinity lock support
 - MacOS support
 - Web-based/API affinity reporting/control
 - Akka integration extension
 - Vert.X integration extension