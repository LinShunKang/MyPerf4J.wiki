MyPerf4J supports [InfluxDB](https://portal.influxdata.com/downloads) for data storage by default.

* MyPerf4J writes metrics in LineProtocol format to the user-specified log file.
* Read data from the log file via [Telegraf](https://portal.influxdata.com/downloads) and import it into InfluxDB.

Specific steps are as follows:
* Configure `MetricsProcessorType=2`
* InfluxDB
  * Install [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/installation/)
  * Start [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/getting-started/)
* [Next Step](https://github.com/ThinkpadNC5/MyPerf4J/wiki/Telegraf)
