MyPerf4J supports [InfluxDB](https://portal.influxdata.com/downloads) for data storage by default.

### 3.x
* MyPerf4J writes metrics in LineProtocol format to the user-specified InfluxDB.

Specific steps are as follows:
* Modify `MyPerf4JPropFile` 
   - Configure `metrics.exporter=http.influxdb`
   - Configure `influxdb.host`、`influxdb.port`、`influxdb.database` etc.
* InfluxDB
  * Install [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/installation/)
  * Start [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/getting-started/)
* [Next Step](https://github.com/ThinkpadNC5/MyPerf4J/wiki/Grafana)


***

### 2.x and before

* MyPerf4J writes metrics in LineProtocol format to the user-specified log file.
* Read data from the log file via [Telegraf](https://portal.influxdata.com/downloads) and import it into InfluxDB.

Specific steps are as follows:
* Configure `MetricsProcessorType=2`
* InfluxDB
  * Install [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/installation/)
  * Start [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/getting-started/)
* [Next Step](https://github.com/ThinkpadNC5/MyPerf4J/wiki/Telegraf)
