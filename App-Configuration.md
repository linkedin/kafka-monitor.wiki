The most flexible way to start Kafka Monitor is to run `kafka-monitor-start.sh` with a config file, which allows you to instantiate multiple Service or App that are already implemented in Kafka Monitor and tune their configs to monitor your clusters. See [here](https://github.com/linkedin/kafka-monitor/blob/master/config/kafka-monitor.properties) for an example config file.

In this section we list the configurations of the App classes that have been implemented in Kafka Monitor.

## SingleClusterMonitor Configuration Parameters

SingleClusterMonitor directly passes configs to ProduceService and ConsumeService. Thus its configuration parameters are the union of the configuration parameters of these two services. See [[Service Configuration]] for parameters of ProduceService and ConsumeService.

## Configure ProduceService and ConsumeService in Different JVMs
![Separate JVMs](https://camo.githubusercontent.com/aa136fd237e080f84f48e05302ce3e6ad163df9e/68747470733a2f2f73637265656e73686f742e636c69636b2f323031382d31302d32325f31302d31382d32315f6f347131672e706e67)

Here's an example config that just runs the ConsumeService. Please include `produce-service` in combination with the following for the metrics to work:
```json
"consume-service": {
    "class.name": "com.linkedin.kmf.services.ConsumeService",
    "topic": "kafka-monitor-topic",
    "zookeeper.connect": "localhost:2181",
    "bootstrap.servers": "localhost:9092",
    "consume.latency.sla.ms": "20000",
    "consume.consumer.props": {
    }
  }
```
