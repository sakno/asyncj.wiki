AsyncJ Framework
====

## Performance
I choose the Akka Framework in conjuction with Scala libraries as opponents for AsyncJ in the benchmarks.
> Akka and Scala doesn't rewritten for Java 8 using lambdas, therefore, the following benchmarks are dirty

### Pipelining benchmark
The benchmark source code located [here](https://github.com/sakno/asyncj/blob/master/src/test/java/org/asyncj/ComparisonBenchmarkWithScala.java#L24). Pipelining test is a good benchmark that demonstrates overhead on Future instantiation, internal processing inside of Future implementation and cascade Futures pipelining. The result of this benchmark you can see on the following image:

![Pipelining Benchmark](/images/akka-pipelining-benchmark.jpg)
