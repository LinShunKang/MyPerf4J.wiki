An extremely fast, non-intrusive Java method performance monitoring and statistics tool. Inspired by [perf4j](https://github.com/perf4j/perf4j) and [TProfiler](https://github.com/alibaba/TProfiler).
Committed to becoming a performance monitoring and statistics tool that can be used for a long time in a production environment!

MyPerf4J injects the time acquisition program into the bytecode when the JVM starts. The entire process does not need to modify the application source code. The runtime will write data to the log file.

MyPerf4J is designed for high-concurrency and low-latency applications. It consumes very little performance, can be used for a long time, and does not affect the GC.