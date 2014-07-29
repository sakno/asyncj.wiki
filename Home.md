AsyncJ utilizes the power of Java 8 lambda expressions to simplify asynchronous programming. Architecturally, AsyncJ consists of the following core components:

1. [Task Scheduler](https://github.com/sakno/asyncj/blob/master/src/main/java/org/asyncj/TaskScheduler.java) is an extended version of [ExecutorService](http://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html) interface used for submitting asynchronous tasks. Priority-based task scheduling is supported by [PriorityTaskScheduler](https://github.com/sakno/asyncj/blob/master/src/main/java/org/asyncj/PriorityTaskScheduler.java) interface.
1. [Asynchronous result](https://github.com/sakno/asyncj/blob/master/src/main/java/org/asyncj/AsyncResult.java) is extended version of [Future](http://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Future.html) interface that supports pipelining and other routines for communication with asynchronous computation.

As you can see, AsyncJ Framework represents an extension of [Java Concurrent Utilities](http://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html). Therefore, it is very easy to use AsyncJ in your code.

Additionally, AsyncJ provides the following advanced reusable components:

1. [AsyncUtils](https://github.com/sakno/asyncj/blob/master/src/main/java/org/asyncj/AsyncUtils.java) class with set of static methods implementing core asynchronous computation algorithms (such as reduce and mapReduce) and utility methods for asynchronous programming.
1. [AbstractAsyncResourceAccess](https://github.com/sakno/asyncj/blob/master/src/main/java/org/asyncj/AbstractAsyncResourceAccess.java) class that may be used as a wrapper for synchronous data structures, such as _HashMap_, _ArrayList_ and etc.

[org.asyncj.impl](https://github.com/sakno/asyncj/tree/master/src/main/java/org/asyncj/impl) package provides default implementations of _TaskScheduler_, _AsyncResult_, _PriorityTaskScheduler_. The default task scheduler (with or without priorities) implementation based on [ThreadPoolExecutor](http://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ThreadPoolExecutor.html) class from Java class library.

## Quick Guide


## Performance
I choose the Akka Framework in conjuction with Scala libraries as opponents for AsyncJ in the benchmarks.
> Akka and Scala doesn't rewritten for Java 8 using lambdas, therefore, the following benchmarks are dirty

### Pipelining benchmark
The benchmark source code is located [here](https://github.com/sakno/asyncj/blob/master/src/test/java/org/asyncj/ComparisonBenchmarkWithScala.java). Pipelining test is a good benchmark that demonstrates overhead on Future instantiation, internal processing inside of Future implementation and cascade Futures pipelining. The following image shows the benchmark result:
[[/images/akka-pipelining-benchmark.jpg]]

Summary, AsyncJ is faster than Akka/Scala on 28.58%. 

Configuration of computer on which this benchmark was executed:
```
OS
Linux version 3.13.0-32-generic (buildd@kissel) (gcc version 4.8.2 (Ubuntu 4.8.2-19ubuntu1) ) #57-Ubuntu SMP Tue Jul 15 03:51:08 UTC 2014

CPU
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                2
On-line CPU(s) list:   0,1
Thread(s) per core:    1
Core(s) per socket:    2
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 15
Stepping:              13
CPU MHz:               800.000
BogoMIPS:              3989.55
Virtualization:        VT-x
L1d cache:             32K
L1i cache:             32K
L2 cache:              2048K
NUMA node0 CPU(s):     0,1

RAM
MemTotal:        4038448 kB
Form Factor:     DIMM
Speed:           667 MHz
``` 

Information about JRE:
```
java version "1.8.0_05"
Java(TM) SE Runtime Environment (build 1.8.0_05-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.5-b02, mixed mode)

/usr/lib/jvm/jdk1.8.0_05/bin/java -ea -Dfile.encoding=UTF-8
```

You can see benchmark data in `scala-akka-benchmark.ods` (LibreOffice Calc format) file at root of the repository.