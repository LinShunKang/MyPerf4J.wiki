MyPerf4J 默认支持使用 [InfluxDB](https://portal.influxdata.com/downloads) 进行数据存储

### 3.x 
* MyPerf4J 向用户指定的 InfluxDB 中写入 LineProtocol 格式的性能统计数据

具体步骤如下：
* 修改 `MyPerf4JPropFile` 配置文件
   - 配置 `metrics.exporter` 为 `http.influxdb`
   - 配置 `influxdb.host`、`influxdb.port`、`influxdb.database` 等配置项
* MyPerf4J 同时支持 InfluxDB v1.x 和 v2.x 的版本：
    * InfluxDB v1.x
        * [安装并启动](https://docs.influxdata.com/influxdb/v1.8/introduction/install/)
    * InfluxDB v2.x
        * [安装并启动](https://docs.influxdata.com/influxdb/v2.1/install/)
* [下一步](https://github.com/LinShunKang/MyPerf4J/wiki/Grafana_)


***

### 2.x 及其之前
* MyPerf4J 向用户指定的日志文件中写入 LineProtocol 格式的性能统计数据
* 通过日志收集器 [Telegraf](https://portal.influxdata.com/downloads) 从日志文件中读取数据并导入 InfluxDB 中。

具体步骤如下：
* 修改 `MyPerf4JPropFile` 配置文件，把 `MetricsProcessorType` 配置为 2
* InfluxDB v1.x
    * [安装并启动](https://docs.influxdata.com/influxdb/v1.8/introduction/install/)
* [下一步](https://github.com/ThinkpadNC5/MyPerf4J/wiki/Telegraf_)