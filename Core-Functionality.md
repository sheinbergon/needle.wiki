This section of the wiki covers core concepts and functionality. 

These are the foundations on which the entire **_needle_** suite of libraries and modules are built upon. 
Taking the time to get acquainted with them will help you use this library properly and avoid operational errors. 

## Affinity Descriptor

Simply put, an `AffinityDescriptor` contains core affinity specifications. It allows the programmer to instruct the library to set specific affinity constraints.

It has two factory methods you can choose from

### Textual specification based instantiation
```java
var descriptor = AffinityDescriptor.from("0-3");
```
### Binary mask based instantiation
```java
var descriptor = AffinityDescriptor.from(15);
```
Note that the above two affinity descriptors are effectually identical:
* `"0-3"` implies the first 4 cores, as the core count starts at 0.
* 15 in binary is 1111, which again implies the inclusion of the first 4 cores.

Using either `AffinityDescriptor.from("")` or `AffinityDescriptor.from(0)` , will result in no affinity (empty) descriptor.
This is useful for scenarios where affinity settings are irrelevant or undesired (for example, when running tests)

## Minimal Integration


## PinnedThread