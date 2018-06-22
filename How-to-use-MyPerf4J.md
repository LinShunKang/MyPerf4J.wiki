* Package
    - git clone git@github.com:ThinkpadNC5/MyPerf4J.git
    - mvn clean package
    - rename MyPerf4J-ASM-${MyPerf4J-version}.jar to MyPerf4J-ASM.jar
* Configuration
    - myPerf4J.properties
    
        | Property | Type | Required | Default | Comment |
        | --- | --- | --- | --- | --- |
        | PerfStatsProcessor | Class | No | cn.myperf4j.core.util.DefaultPerfStatsProcessor | Configure PerfStatsProcessor |
        | RecorderMode | String | No | rough | Configure RecordMode，accurate/rough |
        | MillTimeSlice | Int | No | 30000 | Configure TimeSlice，time unit: ms，min:30s，max:600s |
        | IncludePackages | String | Yes |  | Configure packages to injects，separated with ';' |
        | ExcludePackages | String | No |  | Configure packages not to injects，separated with ';' |
        | Debug.PrintDebugLog | Boolean | No | false | Configure print debug，true/false |
        | ExcludeMethods | String | No |  | Configure methods not to injects，separated with ';' |
        | ExcludePrivateMethod | Boolean | No | true | Configure injects private method or not |
        | ExcludeClassLoaders | String | No |  | Configure ClassLoader not to injects，separated with ';' |
        | ProfilingParamsFile | String | No |  | The configuration file performs memory usage tuning by specifying certain method execution time thresholds, such as `/your/path/to/myPerf4J.profilingParams`|
        | ProfilingTimeThreshold | Int | Yes |  | General method execution time threshold in ms |
        | ProfilingOutThresholdCount | Int | Yes |  | The number of times the method execution time threshold is exceeded in a time slice, valid only when RecorderMode=accurate |

    - myPerf4J.profilingParams
       
     ```
     #The format is: fullClassName.methodName=methodExecutionTimeThreshold:numberOfTimesTheMethodExecutionTimeThresholdIsExceeded
    cn.perf4j.demo.UserServiceImpl.getId1=10:10
    cn.perf4j.demo.UserServiceImpl.getId2=20:20
    ```
        
* Deploy
    - Add VM options: `-javaagent:/your/path/to/MyPerf4J-ASM.jar`
    - Add VM options: `-DMyPerf4JPropFile=/your/path/to/myPerf4J.properties`, and add properties in `/your/path/to/myPerf4J.properties`

* Uninstall

    Remove the relevant parameter in the VM startup parameter `-javaagent:/your/path/to/MyPerf4J-ASM.jar` `-DMyPerf4JPropFile=/your/path/to/myPerf4J.properties`. Restart the application to uninstall the tool.
