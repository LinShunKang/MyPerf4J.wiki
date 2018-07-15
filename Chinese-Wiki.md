## MyPerf4J 是什么
一个极快、无侵入的Java方法性能监控和统计工具。受 [perf4j](https://github.com/perf4j/perf4j) and [TProfiler](https://github.com/alibaba/TProfiler)启发而来。

致力于成为一个可在生产环境长时间运行的性能监控和统计工具。

MyPerf4J利用ASM在JVM启动时通过JavaAgent方式对把时间采集逻辑注入到字节码中，整个过程无需修改应用源码。

MyPerf4J是针对高并发、低延迟应用设计的，对性能消耗非常小，可以在线上长期使用，并且不影响应用程序的GC。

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
        - TP90: 在一个时间段内（如1分钟），统计该方法每次调用所消耗的时间，并将这些时间按从小到大的顺序进行排序，取第90%的那个值作为TP90值；

## 如何使用MyPerf4J
* 打包
    - git clone git@github.com:ThinkpadNC5/MyPerf4J.git
    - mvn clean package
    - 把 MyPerf4J-ASM-${MyPerf4J-version}.jar 重命名为 MyPerf4J-ASM.jar
* 配置
    - myPerf4J.properties
    
        | 属性 | 类型 | 必填 | 默认值 | 说明 |
        | --- | --- | --- | --- | --- |
        | PerfStatsProcessor | Class | No | cn.myperf4j.core.util.DefaultPerfStatsProcessor | 配置自定义的PerfStatsProcessor |
        | RecorderMode | String | No | rough | 配置RecordMode，包含accurate和rough两个模式 |
        | MillTimeSlice | Int | No | 30000 | 配置统计时间片，单位为ms，最小1s，最大600s |
        | BackupRecordersCount | Int | No | 1 | 配置备用Recorders的数量，最小1，最大8；当你的应用程序拥有非常多的方法需要监控并且你配置的MillTimeSlice比较小时，可以适当的提高BackupRecordersCount的数值。|
        | IncludePackages | String | Yes |  | 配置需要进行监控的包的前缀，支持多个包路径，每个包路径用英文';'分隔 |
        | ExcludePackages | String | No |  | 配置不需要进行监控的包的前缀，支持多个包路径，每个包路径用英文';'分隔 |
        | Debug.PrintDebugLog | Boolean | No | false | 配置是否打印debug日志，可配置为true/false |
        | ExcludeMethods | String | No |  | 配置不需要进行监控的方法名，每个方法名用英文';'分隔 |
        | ExcludePrivateMethod | Boolean | No | true | 配置是否要排除私有方法，可配置为true/false |
        | ExcludeClassLoaders | String | No |  | 配置不需要进行监控的ClassLoader，支持多个ClassLoader，每个ClassLoader路径用英文';'分隔 |
        | ProfilingParamsFile | String | No |  | 配置ProfilingParamsFile文件的路径；用于对MyPerf4J进行内存占用调优；形如： `/your/path/to/myPerf4J.profilingParams`|
        | ProfilingTimeThreshold | Int | Yes |  | 通用的方法响应时间阈值，单位为ms |
        | ProfilingOutThresholdCount | Int | Yes |  | 方法响应时间超出ProfilingTimeThreshold指定阈值的次数，仅在RecorderMode=accurate时有效 |
        
    - 关于Rough模式与Accurate模式
        - Rough模式
            - 精度略差，会丢弃响应时间超过指定阈值的记录
            - 更加节省内存，只使用数组来记录响应时间
            - 速度略快一些
            - 默认
    
        - Accurate模式
            - 精度高，会记录所有的响应时间
            - 相对耗费内存，使用数组+Map来记录响应时间
            - 速度略慢一些
            - 需要在`/your/path/to/myPerf4J.properties`加入配置：RecorderMode=accurate 
    
        - 建议
            - 对于内存敏感或精度要求不是特别高的应用，推荐使用Rough模式
            - 对于内存不敏感且精度要求特别高的应用，推荐使用Accurate模式
            
    - 如果你想要对MyPerf4J的内存占用进行调优，你可以在`/your/path/to/myPerf4J.properties`中指定`ProfilingParamsFile`，然后对指定方法设置方法响应时间阈值和超出阈值的次数：      
    
        ```    
        #配置的格式为: 
        #fullClassName.methodName=方法响应时间阈值:超出阈值的次数
        cn.perf4j.demo.UserServiceImpl.getId1=10:10
        cn.perf4j.demo.UserServiceImpl.getId2=20:20      
        ```

    - 如果你想要定制性能统计数据，你需要在`pom.xml`文件中添加依赖，然后创建一个实现了`PerfStatsProcessor`接口的类。
        - 添加Maven依赖
        
            ```
            <dependencies>
                <dependency>
                    <groupId>MyPerf4J</groupId>
                    <artifactId>MyPerf4J-Base</artifactId>
                    <version>${MyPerf4J-version}</version>
                </dependency>
            </dependencies>
            ```
    
        - 创建一个实现了`PerfStatsProcessor`接口的类
        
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
            
* 部署
    - 在JVM启动参数里添加: `-javaagent:/your/path/to/MyPerf4J-ASM.jar`
    - 在JVM启动参数里添加: `-DMyPerf4JPropFile=/your/path/to/myPerf4J.properties`, 并且在`/your/path/to/myPerf4J.properties`中添加响应的配置
    - 运行你的程序，可以在日志文件中看到以下输出，默认打印到stdout.log: 

        ```
        2018-07-01 23:40:24.2 [MyPerf4J] INFO RecorderMaintainer.roundRobinProcessor finished!!! cost: 0ms
        2018-07-01 23:40:24.3 [MyPerf4J] INFO RecorderMaintainer.backgroundProcessor finished!!! cost: 1ms
        MyPerf4J Performance Statistics [2018-07-01 23:40:23, 2018-07-01 23:40:24]
        Api[2/3]                    RPS  Avg(ms)  Min(ms)  Max(ms)   StdDev     Count     TP50     TP90     TP95     TP99    TP999   TP9999  TP99999    TP100
        UserServiceImpl.getId1  7454181     0.00        0        0     0.00   7454181        0        0        0        0        0        0        0        0
        UserServiceImpl.getId2  7454180     0.00        0        0     0.00   7454180        0        0        0        0        0        0        0        0
        ```    

* 卸载

    在JVM启动参数中去掉相关参数 `-javaagent:/your/path/to/MyPerf4J-ASM.jar` `-DMyPerf4JPropFile=/your/path/to/myPerf4J.properties`。重启即可卸载此工具。

## MyPerf4J的实现原理
### 整体架构
![Markdown](https://raw.githubusercontent.com/ThinkpadNC5/Pictures/master/MyPerf4J_%20%E6%95%B4%E4%BD%93%E6%9E%B6%E6%9E%84%E5%9B%BE.jpeg)
### 数据采集
![Markdown](http://wx2.sinaimg.cn/large/007buN1uly1ft2tq60aonj31kw0rcai2.jpg)

### 数据存储
![Markdown](http://wx4.sinaimg.cn/large/007buN1uly1ft2tqg5ve0j31kw0ofq9v.jpg)

### 数据处理
![Markdown](http://wx4.sinaimg.cn/large/007buN1uly1ft2tv6xsq0j31kw11uwod.jpg)