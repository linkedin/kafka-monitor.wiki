Here are a few things that we plan to work on to make Kafka Monitor more
useful.

### Integration with Graphite and similar frameworks
It is useful for users to be able to view all kakfa-related metrics from one web service in their organization. Graphite is one of the most popular open source solutions that allow users to store metrics and view metrics as time-series graphs. We plan to improve the existing DefaultMetricsReporterService so that users can export Kafka Monitor metrics to Graphite and other metrics storage services that they choose.

### Various improvements to test scheduling
Users should have the ability to schedule custom actions (e.g. broker bounce, broker hard kill) to be executed at regular interval. This can be used together with other services to make assertions (e.g. no message loss, no message reorder) about kafka's performance under a variety of scenarios. This can be deployed your private kafka cluster to test kafka's performance and fault tolerance.

### Automatic cluster deployment
Another future work is to provide capability to deploy kafka cluster using Apache Kafka with the user-specified git hash value. This allows us to automatically test a range of kafka commits to capture bugs that may be missed by Apache Kafka's unit tests or system tests.

