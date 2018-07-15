MyPerf4J本身不访问InfluxDB，而是通过把统计数据写入日志文件中，通过[Telegraf](https://docs.influxdata.com/telegraf/v1.7/)把统计数据导入InfluxDB中。

