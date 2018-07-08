## MyPerf4J 是什么
一个极快、无侵入的Java方法性能监控和统计工具。受 [perf4j](https://github.com/perf4j/perf4j) and [TProfiler](https://github.com/alibaba/TProfiler)启发而来。

致力于成为一个可在生产环境长时间运行的性能监控和统计工具。

MyPerf4J在JVM启动时通过JavaAgent方式把时间采集逻辑注入到字节码中，整个过程无需修改应用源码。

MyPerf4J是针对大型Web应用设计的，对性能消耗非常小可以在线上长期使用，并且不影响应用程序的GC。

未完待续...