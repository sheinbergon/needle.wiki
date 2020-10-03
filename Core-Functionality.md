This section of the wiki covers core concepts and functionality. 

These are the foundations on which the entire **_needle_** suite of libraries and modules are built upon. 
Taking the time to familiarize yourself them will help you make the most out of this library while avoiding operational errors. 

## Affinity Descriptor

Simply put, an `AffinityDescriptor` contains core affinity specifications. It has two factory methods you can choose from

#### Textual specification
```java
var descriptor = AffinityDescriptor.from("0-2,4");
```
#### Binary mask
```java
var descriptor = AffinityDescriptor.from(23);
```
#### Notes
* The above two affinity descriptors are effectually identical: `"0-2,4"` implies cores 1,2,3 and 5 (the core count starts at 0) while `15` in binary is 10111, which refers to the same core range exactly.
* Using either `AffinityDescriptor.from("")` or `AffinityDescriptor.from(0)` will result in a '_no affinity_' (empty) descriptor. This is useful for scenarios where affinity settings are irrelevant or undesired (for example, when running tests)

## PinnedThread

## Minimal Integration

In scenarios where it's undesirable or impossible to replace `Thread` implementations with `PinnedThread`, you can apply affinity setting from within the `run()` method in the following way:

```java
// Put the affinity setting inside the Runnable
Runnable runnable = () -> {
    var descriptor = AffinityDescriptor.from("0-1,3");
    Needle.affinity(descriptor);

    // Put the rest of your code here
};

// Create a thread and start it
Thread thread = new Thread(runnable);
thread.start();
```