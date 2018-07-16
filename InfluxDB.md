MyPerf4J supports [InfluxDB](https://portal.influxdata.com/downloads) for data storage by default.

* MyPerf4J writes performance statistics in LineProtocol format to the user-specified log file via [InfluxDBLoggerProcessor](https://github.com/ThinkpadNC5/MyPerf4J/blob/develop/MyPerf4J-Extension/src/main/java/cn/myperf4j/ext/psp/InfluxDBLoggerProcessor.java).
* Read data from the log file via [Telegraf](https://portal.influxdata.com/downloads) and import it into InfluxDB.

