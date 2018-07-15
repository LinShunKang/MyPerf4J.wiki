MyPerf4J默认支持使用[InfluxDB](https://portal.influxdata.com/downloads)进行数据存储: 
* MyPerf4J通过[InfluxDBLoggerProcessor.java](https://github.com/ThinkpadNC5/MyPerf4J/blob/develop/MyPerf4J-Extension/src/main/java/cn/myperf4j/ext/psp/InfluxDBLoggerProcessor.java)向用户指定的日志文件中写入LineProtocol格式的性能统计数据
* 用户需要通过日志收集器[Telegraf](https://portal.influxdata.com/downloads)从日志文件中读取数据并导入InfluxDB中。