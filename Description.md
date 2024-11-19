In this section, the main components and behaviours are described. 

## LIMITLESS

Initially, LIMITLESS was designed following the Tree-Based Overlays Network (TBON) architecture. It offers simplicity and scalability and allows the implementation of fault tolerance mechanisms. It consists of one LIMITLESS Daemon Monitor (LDM) per node, which periodically collects the performance metrics; a set of LIMITLESS DaeMon Aggregators (LDAs), that forwards the information from the LDMs to other aggregators or servers; and the LIMITLESS DaeMon Server (LDS) that gathers and stores the monitoring information in a log or a database (it supports connections to Redis, Influx and ElasticSearch). 

![topology](https://github.com/user-attachments/assets/ba00021c-42c2-417c-baaf-bd15a4b45811)


### Summarizing, LIMITLESS components are:
* LIMITLESS Daemon Monitor (LDM): Collects and sends the performance counters in
the nodes.
* LIMITLESS Daemon Aggregator (LDA): Aggregates and retransmits the received
performance counters from the LDMs.
* LIMITLESS Daemon Server (LDS): Unpacks and processes the monitoring packets.

### Scalability and fault tolerance 

Thanks to this deployment structure, the monitor can scale and process the data as the user needs. There are two ways to deploy the monitoring tool:

* Small/Medium cluster (up to 200 nodes): One LDS can manage 200 LDMs.

* Large-scale clusters: In this case, each LDM should send the collected metrics to a certain LDA (the topology is designed by the user). The LDA aggregates the received metrics from the LDMs and retransmits the result to the LDS or another LDA (if more
than one aggregation layer is required).

Besides, this tool includes the possibility of defining two backup LDSs/LDAs per component to increase the fault tolerance. This enables the Triple Modular Redundancy (TMR) mode. Once a process tries to retransmit the information to the first LDS/LDA in the list, if the connection fails, the component tries to send the data to one of the backup addresses, and so on. This process lasts until a new packet of data is collected or arrives, the moment when the process of retransmission starts again.

## ** Update 2024: 

A new version of this tool has changed this behaviour. Due to this, please, consider the following changes: 

- TBON and LDS/LDAs are optional features. Based on the requirements imposed in the last collaborations, it is preferable to use fast and lightweight databases to centralize and explore the data. Due to this, the monitoring daemon has been redesigned to work independently and to send the information to the most used databases (Redis and InfluxDB2). 




