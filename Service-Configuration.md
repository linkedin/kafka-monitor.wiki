
The most flexible way to start kafka-monitor is to run `kafka-monitor-start.sh` with a config file, which allows you to instantiate multiple Service or App that are already implemented in Kafka Monitor and tune their configs to monitor your clusters. See [here](https://github.com/linkedin/kafka-monitor/blob/master/config/kafka-monitor.properties) for an example config file.

In this section we list the configurations of the Service classes that have been implemented in Kafka Monitor.

## SingleClusterMonitor Configuration Parameters

SingleClusterMonitor directly passes configs to ProduceService and ConsumeService. Thus its configuration parameters are the union of the configuration parameters of these two services. See [[Service Configuration]] for parameters of ProduceService and ConsumeService.
