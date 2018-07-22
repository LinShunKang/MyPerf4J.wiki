## 扩展PerfStatsProcessor
PerfStatsProcessor是用于处理MyPerf4J所统计出的性能数据的Processor，通过SPI的方式进行扩展。

具体步骤如下:
* 添加Maven依赖
    ```
    <dependency>
        <groupId>MyPerf4J</groupId>
        <artifactId>MyPerf4J-Base</artifactId>
        <version>${MyPerf4J-version}</version>
    </dependency>
    ```
    
* 创建一个实现了`PerfStatsProcessor`接口的类  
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
    
* 在`MyPerf4JPropFile`配置文件中指定
    ```
    PerfStatsProcessor=cn.perf4j.demo.MyPerfStatsProcessor
    ```