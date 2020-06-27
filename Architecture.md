MyPerf4J supports two deployment structures:
* 3.x
![Markdown](https://raw.githubusercontent.com/LinShunKang/Objects/master/images/MyPerf4J_Architecture_EN_3.0.png)
* 3.x and before
![Markdown](https://raw.githubusercontent.com/ThinkpadNC5/Pictures/master/MyPerf4J_ArchitectureV2.jpeg)

Specification of Component's Role

| Component| Component Spec |
| --- | --- |
| Java Application | The container manages the services's lifetime |
| MyPerf4J | Metrics collection and statistics |
| Collector | Metrics log collector |
| Storage | Storage platform |
| Dashboard | Visualization platform |

Component relationship
* MyPerf4J periodically writes metrics in the specified time slice to the log file.
* Collector reads metrics from log files and writes them to Storage
* Dashboard reads data from Storage and displays it

**Note**, MyPerf4J** only provides **MyPerf4J itself, and the rest of the components need to be selected by the user.
The advantages of doing this are as follows:
* Keep MyPerf4J streamlined
* Robustness, whether Collector, Storage or Dashboard crashed, does not affect data acquisition of MyPerf4J, nor does it lose data collected.
* Diversity, Collector can be Telegraf or Filebeat; Storage can be either InfluxDB or OpenTSDB; Dashboard can be Grafana or Chronograf.