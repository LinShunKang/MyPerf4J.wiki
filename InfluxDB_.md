MyPerf4J默认支持使用[InfluxDB](https://portal.influxdata.com/downloads)进行数据存储

* MyPerf4J通过[InfluxDBLoggerProcessor](https://github.com/ThinkpadNC5/MyPerf4J/blob/develop/MyPerf4J-Extension/src/main/java/cn/myperf4j/ext/psp/InfluxDBLoggerProcessor.java)向用户指定的日志文件中写入LineProtocol格式的性能统计数据
* 通过日志收集器[Telegraf](https://portal.influxdata.com/downloads)从日志文件中读取数据并导入InfluxDB中。

具体步骤如下：
* 配置[InfluxDBLoggerProcessor](https://github.com/ThinkpadNC5/MyPerf4J/wiki/%E9%85%8D%E7%BD%AE#%E5%85%B3%E4%BA%8Eperfstatsprocessor)为MyPerf4J的PerfStatsProcessor
* InfluxDB
    * 安装 [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/installation/)
    * 启动 [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/getting-started/)
* [下一步](https://github.com/ThinkpadNC5/MyPerf4J/wiki/Telegraf_)