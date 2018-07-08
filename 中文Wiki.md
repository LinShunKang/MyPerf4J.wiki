## MyPerf4J 是什么
一个极快、无侵入的Java方法性能监控和统计工具。受 [perf4j](https://github.com/perf4j/perf4j) and [TProfiler](https://github.com/alibaba/TProfiler)启发而来。

致力于成为一个可在生产环境长时间运行的性能监控和统计工具。

MyPerf4J在JVM启动时通过JavaAgent方式把时间采集逻辑注入到字节码中，整个过程无需修改应用源码。

MyPerf4J是针对大型应用设计的，对性能消耗非常小，可以在线上长期使用，并且不影响应用程序的GC。

## MyPerf4J 能做什么
MyPerf4J可以统计以下几个性能指标: 
* RPS: 每秒请求数
* Count: 总请求数
* RT: 方法响应时间
    - Avg: 方法平均响应时间
    - Min: 方法最小响应时间
    - Max: 方法最大响应时间
    - StdDev: 方法响应时间的标准差
    - TP50, TP90, TP95, TP99, TP999, TP9999, TP99999, TP100
        - TP: Top百分数(Top Percentile)
        - TP90: 在一个时间段内（如5分钟），统计该方法每次调用所消耗的时间，并将这些时间按从小到大的顺序进行排序，取第90%的那个值作为TP90值；

未完待续...