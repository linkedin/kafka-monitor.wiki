
The most flexible way to start kafka-monitor is to run `kafka-monitor-start.sh` with a config file, which allows you to instantiate multiple Service or App that are already implemented in Kafka Monitor and tune their configs to monitor your clusters. See [here](https://github.com/linkedin/kafka-monitor/blob/master/config/kafka-monitor.properties) for an example config file.

In this section we list the configurations of the Service classes that have been implemented in Kafka Monitor. You can also visit the source code for up-to-date configures of each service (e.g. [ProduceServiceConfig](https://github.com/linkedin/kafka-monitor/blob/master/src/main/java/com/linkedin/kmf/services/ProduceService.java)).

## Produce Service Configuration Parameters
<table class="data-table"><tbody>
<tr>
<th>Name</th>
<th>Description</th>
<th>Type</th>
<th>Default</th>
<th>Valid Values</th>
<th>Importance</th>
</tr>
<tr>
<td>bootstrap.servers</td><td>A list of host/port pairs to use for establishing the initial connection to the Kafka cluster. The client will make use of all servers irrespective of which servers are specified here for bootstrapping&mdash;this list only impacts the initial hosts used to discover the full set of servers. This list should be in the form <code>host1:port1,host2:port2,...</code>. Since these servers are just used for the initial connection to discover the full cluster membership (which may change dynamically), this list need not contain the full set of servers (you may want more than one, though, in case a server is down).</td><td>string</td><td></td><td></td><td>high</td></tr>
<tr>
<td>zookeeper.connect</td><td>Zookeeper connect string.</td><td>string</td><td></td><td></td><td>high</td></tr>
<tr>
<td>produce.partitioner.class</td><td>KMPartitioner class that corresponds to the partitioner used in the target cluster.</td><td>class</td><td>class com.linkedin.kmf.partitioner.NewKMPartitioner</td><td></td><td>high</td></tr>
<tr>
<td>topic</td><td>Topic to be used by the service.</td><td>string</td><td>kafka-monitor-topic</td><td></td><td>medium</td></tr>
<tr>
<td>produce.producer.class</td><td>Producer class that will be instantiated as producer in the produce service. It can be NewProducer, or full class name of any class that implements the KMBaseProducer interface. </td><td>string</td><td>com.linkedin.kmf.producer.NewProducer</td><td></td><td>low</td></tr>
<tr>
<td>produce.producer.id</td><td>Client id that will be used in the record sent by produce service.</td><td>string</td><td>kmf-producer</td><td></td><td>low</td></tr>
<tr>
<td>produce.record.delay.ms</td><td>The gap in ms between records sent to the same partition by produce service.</td><td>int</td><td>100</td><td></td><td>low</td></tr>
<tr>
<td>produce.record.size.byte</td><td>Size of record in bytes sent by produce service.</td><td>int</td><td>100</td><td></td><td>low</td></tr>
<tr>
<td>produce.sync</td><td>If true, and if this is supported by the producer class, messages are sent synchronously</td><td>boolean</td><td>true</td><td></td><td>low</td></tr>
<tr>
<td>produce.thread.num</td><td>Number of threads that produce service uses to send records.</td><td>int</td><td>5</td><td>[1,...]</td><td>low</td></tr>
</tbody></table>

## Consume Service Configuration Parameters
<table class="data-table"><tbody>
<tr>
<th>Name</th>
<th>Description</th>
<th>Type</th>
<th>Default</th>
<th>Valid Values</th>
<th>Importance</th>
</tr>
<tr>
<td>bootstrap.servers</td><td>A list of host/port pairs to use for establishing the initial connection to the Kafka cluster. The client will make use of all servers irrespective of which servers are specified here for bootstrapping&mdash;this list only impacts the initial hosts used to discover the full set of servers. This list should be in the form <code>host1:port1,host2:port2,...</code>. Since these servers are just used for the initial connection to discover the full cluster membership (which may change dynamically), this list need not contain the full set of servers (you may want more than one, though, in case a server is down).</td><td>string</td><td></td><td></td><td>high</td></tr>
<tr>
<td>zookeeper.connect</td><td>Zookeeper connect string.</td><td>string</td><td></td><td></td><td>high</td></tr>
<tr>
<td>consume.latency.sla.ms</td><td>The maximum latency of message delivery under SLA. Consume availability is measured as the fraction of messages that are either lost or whose delivery latency exceeds this value</td><td>int</td><td>20000</td><td></td><td>medium</td></tr>
<tr>
<td>consume.consumer.class</td><td>Consumer class that will be instantiated as consumer in the consume service. It can be NewConsumer, OldConsumer, or full class name of any class that implements the KMBaseConsumer interface.</td><td>string</td><td>com.linkedin.kmf.consumer.NewConsumer</td><td></td><td>low</td></tr>
<tr>
<td>consume.latency.percentile.granularity.ms</td><td>This is used to derive the bucket number used to configure latency percentile metric. The latency at the specified percentile should be multiple of this value.</td><td>int</td><td>1</td><td></td><td>low</td></tr>
<tr>
<td>consume.latency.percentile.max.ms</td><td>This is used to derive the bucket number used to configure latency percentile metric. Any latency larger than this max value will be rounded down to the max value.</td><td>int</td><td>5000</td><td></td><td>low</td></tr>
<tr>
<td>topic</td><td>Topic to be used by the service.</td><td>string</td><td>kafka-monitor-topic</td><td></td><td>low</td></tr>
</tbody></table>

## Topic Management Service Parameters

<table class="data-table"><tbody>
<tr>
<th>Name</th>
<th>Description</th>
<th>Type</th>
<th>Default</th>
<th>Valid Values</th>
<th>Importance</th>
</tr>
<tr>
<td>zookeeper.connect</td><td>Zookeeper connect string.</td><td>string</td><td></td><td></td><td>high</td></tr>
<tr>
<td>topic</td><td>Topic to be used by the service.</td><td>string</td><td>kafka-monitor-topic</td><td></td><td>medium</td></tr>
<tr>
<td>topic-management.partitionsToBrokersRatio</td><td>Determines the number of partitions per broker when a topic is created or rebalanced.  ceil(nBrokers * partitionsToBrokerRatio) is used to determine the actual number of partitions when partitions are added or removed.</td><td>double</td><td>2.0</td><td>[1,...]</td><td>low</td></tr>
<tr>
<td>topic-management.partitionsToBrokersRatioThreshold</td><td>The expected ratio of partitions / brokers.  When the actual ratio falls below this threshold new partitions are created.</td><td>double</td><td>1.5</td><td>[1.0,...]</td><td>low</td></tr>
<tr>
<td>topic-management.rebalance.interval.ms</td><td>The gap in ms between the times the cluster balance on the monitored topic is checked.  Set this to a large value to disable automatic topic rebalance.</td><td>int</td><td>600000</td><td>[10,...]</td><td>low</td></tr>
<tr>
<td>topic-management.replicationFactor</td><td>When a topic is created automatically this is the replication factor used.</td><td>int</td><td>1</td><td>[1,...]</td><td>low</td></tr>
<tr>
<td>topic-management.topicCreationEnabled</td><td>When true this automatically creates the topic mentioned by "topic" with replication factor "topic-management.replicationFactorand min ISR of max(topic-management.replicationFactor-1, 1) with number of brokers * "topic-management.partitionsToBrokersRatio" partitions.</td><td>boolean</td><td>true</td><td></td><td>low</td></tr>
<tr>
<td>topic-management.topicFactory.class.name</td><td>The name of the class used to create topics.  This class must implement com.linkedin.kmf.topicfactory.TopicFactory.</td><td>string</td><td>com.linkedin.kmf.topicfactory.DefaultTopicFactory</td><td></td><td>low</td></tr>
</tbody></table>

## Jetty Service Config
<table class="data-table"><tbody>
<tr>
<th>Name</th>
<th>Description</th>
<th>Type</th>
<th>Default</th>
<th>Valid Values</th>
<th>Importance</th>
</tr>
<tr>
<td>jetty.port</td><td>Port to be used by the Jetty service.</td><td>int</td><td>8000</td><td></td><td>low</td></tr>
</tbody></table>

## Default Metrics Reporter Service Parameters

<table class="data-table"><tbody>
<tr>
<th>Name</th>
<th>Description</th>
<th>Type</th>
<th>Default</th>
<th>Valid Values</th>
<th>Importance</th>
</tr>
<tr>
<td>report.metrics.list</td><td>A list of objectName/attributeName pairs used to filter the metrics that will be exported. Only metrics that match any pair in the list will be exported. Each pair is in the form <code>objectName:attributeName<code>, where objectName and attributeName can contain wild card. If no objectName/attributeName is specified, all metrics with JMX prefix kmf.services will be reported</td><td>list</td><td>[kmf.services:*:*]</td><td></td><td>medium</td></tr>
<tr>
<td>report.interval.sec</td><td>The interval in second by which DefaultMetricsReporterService will report the metrics values.</td><td>int</td><td>1</td><td></td><td>low</td></tr>
</tbody></table>

