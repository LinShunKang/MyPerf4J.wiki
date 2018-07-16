MyPerf4J supports [InfluxDB](https://portal.influxdata.com/downloads) for data storage by default.

* MyPerf4J writes performance statistics in LineProtocol format to the user-specified log file via [InfluxDBLoggerProcessor](https://github.com/ThinkpadNC5/MyPerf4J/blob/develop/MyPerf4J-Extension/src/main/java/cn/myperf4j/ext/psp/InfluxDBLoggerProcessor.java).
* Read data from the log file via [Telegraf](https://portal.influxdata.com/downloads) and import it into InfluxDB.

Specific steps are as follows:
* Project dependencies and configuration
    * Add `MyPerf4J-Extension` dependency to pom.xml
    
        ```
            <dependency>
                <groupId>MyPerf4J</groupId>
                <artifactId>MyPerf4J-Extension</artifactId>
                <version>${MyPerf4J-version}</version>
            </dependency>
        ```

    * Configure the dependency of the log framework such as `Logback`/`Log4j`. Let's configure it with `Logback` as an example.
        * Add `Logback` dependency to pom.xml
        
        ```
            <dependency>
                <groupId>ch.qos.logback</groupId>
                <artifactId>logback-classic</artifactId>
                <version>${logback-classic-version}</version>
            </dependency>
        ```
        * Configuring logback.xml
        
        ```
        <?xml version="1.0" encoding="UTF-8"?>
        <configuration scan="true" scanPeriod="30 seconds">
            <appender name="metrics" class="ch.qos.logback.core.rolling.RollingFileAppender">
                <Append>true</Append>
                <file>/data/logs/MyPerf4J/metrics.log</file>
                <encoder>
                    <pattern>%msg%n</pattern>
                    <charset>UTF-8</charset>
                </encoder>
                <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
                    <FileNamePattern>/data/logs/MyPerf4J/metrics.log.%d{yyyy-MM-dd}</FileNamePattern>
                    <MaxHistory>7</MaxHistory>
                </rollingPolicy>
            </appender>
            
            <appender name="metrics-async" class="ch.qos.logback.classic.AsyncAppender">
                <queueSize>1024</queueSize>
                <appender-ref ref="metrics"/>
            </appender>
            
            <logger name="cn.myperf4j.ext.psp.InfluxDBLoggerProcessor" additivity="false">
                    <level value="INFO"/>
                    <appender-ref ref="metrics-async"/>
            </logger>
            
            <root>
                <level value="ERROR"/>
            </root>
        </configuration>
        ```

    * Specify in the `MyPerf4JPropFile` configuration file:
        ```
        PerfStatsProcessor=cn.myperf4j.ext.psp.InfluxDBLoggerProcessor
        ```

* InfluxDB
    * Install [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/installation/)
    * Start [InfluxDB](https://docs.influxdata.com/influxdb/v1.6/introduction/getting-started/)