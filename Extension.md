## Extend PerfStatsProcessor
> PerfStatsProcessor is a processor for processing the performance data counted by MyPerf4J and is extended by SPI.

Specific steps are as follows:
* Add Maven Dependencies
    ```
    <dependency>
        <groupId>MyPerf4J</groupId>
        <artifactId>MyPerf4J-Base</artifactId>
        <version>${MyPerf4J-version}</version>
    </dependency>
    ```
    
* Create a class that implements the `PerfStatsProcessor` interface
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
        public void process(List<PerfStats> perfStatsList, int injectMethodCount, long startMillis, long stopMillis) {
            //You can do anything you want to do :)
            System.out.println(PerfStatsFormatter.getFormatStr(perfStatsList, startMillis, stopMillis));
        }
    
    }
    ```
    
* Specified in the `MyPerf4JPropFile` configuration file
    ```
    PerfStatsProcessor=cn.perf4j.demo.MyPerfStatsProcessor
    ```