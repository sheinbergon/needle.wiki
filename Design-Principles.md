## Origin

Traditional thread-level CPU affinity solutions are utilized in scenarios where, on one hand, compute resource are constrained, while the low-latency, guaranteed execution times are required. HFT (**H**igh-**F**requency-**T**rading) system are often subject to such execution conditions, which is why we usually tend to see software solutions addressing CPU affinity concerns in the context of such system.

While financial trading is one of the most veteran fields to have been revolutionized by the advancements in IT computer technology, the fundamental approach to optimizing critical applications performance in such environments remained mostly the same:

* Keep your application small, simple & lean.
* Choose the most performant tools for the job (i.e. write your code in C/C++, for the very least).
* Deal as little as possible with threading/concurrency concerns.
* Ensure your critical path remains as shortest as possible.

## It's Time to Get With the Times

Of course, and especially in the in the field of algorithmic trading, there are far more drastic approaches (programming entire applications on top of FPGA boards is such an example). But, we also need to acknowledge the fact the IT industry, both in terms of hardware and software, has undergone drastic changes in the past decade or so:
 
* Dozens of new programming languages have sprung up, often exchanging simplicity and ease with optimal performance to a varying degree
* Engineering man-power puts a heavier emphasis on proficiency in upper-level languages. It's much easier to recruit good JVM ecosystem engineers or Node.JS programmers than C/C++ ones.
* Compute resources, even in constrained execution environments (as opposed to various "clouds") are much more abundant. Having 16, 24 or even 64 real cores in a single socket is a much more common sight these days, as opposed to days were the industry was dominated by single core processors.
* We don't really deal with single applications anymore. Instead we build software platforms, most often comprised of a multitude of services running on top of different execution environments and operating systems, spanning across multiple data-centers.
* Following proper software design paradigms (as well as inventing new ones from time to time) has become a true concern in the current day and age. Some of the newer software design paradigms doesn't really go along with single-threaded, simple software design concepts.
* **Data is king**. It's not enough to have our applications, compute constrained as they, just operate (or write logs at best). We need 
 clear a visibility of what's going on in real-time.

## But What Does it All Have to Do With CPU Affinity?