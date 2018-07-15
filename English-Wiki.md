## What is MyPerf4J
An extremely fast, non-intrusive Java method performance monitoring and statistics tool. Inspired by [perf4j](https://github.com/perf4j/perf4j) and [TProfiler](https://github.com/alibaba/TProfiler).
Committed to becoming a performance monitoring and statistics tool that can be used for a long time in a production environment!

MyPerf4J injects the time acquisition program into the bytecode when the JVM starts. The entire process does not need to modify the application source code. The runtime will write data to the log file.

MyPerf4J is designed for high-concurrency and low-latency applications. It consumes very little performance, can be used for a long time, and does not affect the GC.

## What can MyPerf4J do
* RPS: Request per second
* Count: Total requests
* RT: Response time
    - Avg: Method average response time
    - Min: Method minimum response time
    - Max: Method maximum response time
    - StdDev: Method standard deviation of response time
    - TP50, TP90, TP95, TP99, TP999, TP9999, TP99999, TP100
        - TP: Top Percentile
        - TP90: Is a minimum time under which 90% of requests have been served.

## How to use MyPerf4J
* Package
    - git clone git@github.com:ThinkpadNC5/MyPerf4J.git
    - mvn clean package
    - rename MyPerf4J-ASM-${MyPerf4J-version}.jar to MyPerf4J-ASM.jar
* Configuration
    - myPerf4J.properties
    
        | Property | Type | Required | Default | Comment |
        | --- | --- | --- | --- | --- |
        | PerfStatsProcessor | Class | No | cn.myperf4j.core.util.DefaultPerfStatsProcessor | Configure PerfStatsProcessor |
        | RecorderMode | String | No | rough | Configure RecordMode，accurate/rough |
        | MillTimeSlice | Int | No | 30000 | Configure TimeSlice, time unit: ms, min:1s, max:600s |
        | BackupRecordersCount | Int | No | 1 | Configure BackupRecordersCount, min:1s, max:8. When you need to count a large number of method performance data in a smaller MillTimeSlice, you can configure a larger number|
        | IncludePackages | String | Yes |  | Configure packages to injects，separated with ';' |
        | ExcludePackages | String | No |  | Configure packages not to injects，separated with ';' |
        | Debug.PrintDebugLog | Boolean | No | false | Configure print debug, true/false |
        | ExcludeMethods | String | No |  | Configure methods not to injects, separated with ';' |
        | ExcludePrivateMethod | Boolean | No | true | Configure injects private method or not |
        | ExcludeClassLoaders | String | No |  | Configure ClassLoader not to injects，separated with ';' |
        | ProfilingParamsFile | String | No |  | The configuration file performs memory usage tuning by specifying certain method execution time thresholds, such as `/your/path/to/myPerf4J.profilingParams`|
        | ProfilingTimeThreshold | Int | Yes |  | General method execution time threshold in ms |
        | ProfilingOutThresholdCount | Int | Yes |  | The number of times the method execution time threshold is exceeded in a time slice, valid only when RecorderMode=accurate |
        
    - About Rough Mode and Accurate Mode
        - Rough Mode
            - The accuracy is slightly worse, and it will discard the record whose response time exceeds the specified threshold.
            - It saves more memory, and only uses array to record response time.
            - The speed is a little faster.
            - Default mode.
        
        - Accurate Mode
            - High accuracy, records all response times.
            - It consumes relatively memory and uses array & Map to record response time.
            - The speed is slightly slower.
            - Need to add property RecorderMode=accurate in `/your/path/to/myPerf4J.properties`.
        
        - Suggestions
            - For memory-sensitive or precision applications that are not particularly demanding, Rough Mode is recommended.
            - The Accurate Mode is recommended for applications that are insensitive to memory and require high accuracy.

    - If you want to optimize the memory usage of MyPerf4J, you can specify `ProfilingParamsFile` in `/your/path/to/myPerf4J.properties` and specify the execution time threshold of the specific method in `/your/path/to/myPerf4J.profilingParams`:       
    
        ```    
        #The format is: 
        #fullClassName.methodName=methodExecutionTimeThreshold:numberOfTimesTheMethodExecutionTimeThresholdIsExceeded
        cn.perf4j.demo.UserServiceImpl.getId1=10:10
        cn.perf4j.demo.UserServiceImpl.getId2=20:20      
        ```

    - If you need to customize performance statistics, you need to add dependencies in the `pom.xml` file and create a new class that implements the PerfStatsProcessor interface.
        - Add maven dependency in `pom.xml`
        
            ```
            <dependencies>
                <dependency>
                    <groupId>MyPerf4J</groupId>
                    <artifactId>MyPerf4J-Base</artifactId>
                    <version>${MyPerf4J-version}</version>
                </dependency>
            </dependencies>
            ```
    
        - Create a new class that implements the PerfStatsProcessor interface.
        
            ``` 
            package cn.perf4j.demo;
            
            import cn.myperf4j.base.PerfStats;
            import cn.myperf4j.base.PerfStatsFormatter;
            import cn.myperf4j.base.PerfStatsProcessor;
            
            import java.util.List;
            
            /**
             * Created by LinShunkang on 2018/4/9
             */
            public class MyPerfStatsProcessor implements PerfStatsProcessor {
            
                @Override
                public void process(List<PerfStats> perfStatsList, long startMillis, long stopMillis) {
                    //You can do anything you want to do :)
                    System.out.println(PerfStatsFormatter.getFormatStr(perfStatsList, startMillis, stopMillis));
                }
            
            }
            ```
            
* Deploy
    - Add VM options: `-javaagent:/your/path/to/MyPerf4J-ASM.jar`
    - Add VM options: `-DMyPerf4JPropFile=/your/path/to/myPerf4J.properties`, and add properties in `/your/path/to/myPerf4J.properties`
    - Run your application, then you can see these in log file: 

        ```
        2018-07-01 23:40:24.2 [MyPerf4J] INFO RecorderMaintainer.roundRobinProcessor finished!!! cost: 0ms
        2018-07-01 23:40:24.3 [MyPerf4J] INFO RecorderMaintainer.backgroundProcessor finished!!! cost: 1ms
        MyPerf4J Performance Statistics [2018-07-01 23:40:23, 2018-07-01 23:40:24]
        Api[2/3]                    RPS  Avg(ms)  Min(ms)  Max(ms)   StdDev     Count     TP50     TP90     TP95     TP99    TP999   TP9999  TP99999    TP100
        UserServiceImpl.getId1  7454181     0.00        0        0     0.00   7454181        0        0        0        0        0        0        0        0
        UserServiceImpl.getId2  7454180     0.00        0        0     0.00   7454180        0        0        0        0        0        0        0        0
        ```    

* Uninstall

    Remove the relevant parameter in the VM startup parameter `-javaagent:/your/path/to/MyPerf4J-ASM.jar` `-DMyPerf4JPropFile=/your/path/to/myPerf4J.properties`. Restart the application to uninstall the tool.

## The implementation of MyPerf4J
## Architecture
![Markdown](https://raw.githubusercontent.com/ThinkpadNC5/Pictures/master/MyPerf4J_Architecture.jpeg)

## Data Collection
![Markdown](http://wx4.sinaimg.cn/large/007buN1uly1fsmpjm96dnj31kw0snqaf.jpg)

## Data Storage
![Markdown](http://wx3.sinaimg.cn/large/007buN1uly1fsmpg4ud8kj31ku0pwgs3.jpg)

## Data Processing
![Markdown](http://wx4.sinaimg.cn/large/007buN1uly1fsmpfzu4fgj31ko13wk1e.jpg)