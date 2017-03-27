=Produce Service Configuration Parameters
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