Traditional thread-level CPU affinity solutions are utilized in scenarios where, on one hand, compute resource are constrained, while the low-latency, guaranteed execution times are required. HFT (**H**igh-**F**requency-**T**rading) system are often subject to such execution conditions, which is why we usually tend to see software solutions addressing CPU affinity concerns in the context of such system.

While financial trading is one of the most veteran fields to have been revolutionized by the advancements in IT computer technology, the fundamental approach to optimizing critical applications performance in such environments remained mostly the same:

* Keep your application small, simple & lean.
* Choose the most performant tools for the job (i.e. write your code in C/C++, for the very least).
* Deal as little as possible with threading/concurrency concerns.
* Ensure your critical path remains as shortest as possible.

Of course, and especially in the in the field of algorithmic trading, there are far more drastic approaches (programming entire applications on top of FPGA boards is such an example), we also need to acknowledge the IT industry, both in terms of hardware and software, has underwent drastic changes in the past decade or so:

* Dozens of new programming languages have sprung up, often focusing on simplicity and ease of use
