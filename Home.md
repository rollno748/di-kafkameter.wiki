# _Welcome to the di-kafkameter wiki!_

## Introduction
DI-Kafkameter is a JMeter plugin that allows you to test and measure the performance of Apache Kafka. 

## Components
- Producer Compponent
    1. Kafka Producer Config
    2. Kafka Producer Sampler
- Consumer Component
    1. Kafka Consumer Config
    2. Kafka Consumer Sampler 

## Publish a Message to a Topic

To publish/send a message to kafka topic you need to add producer components to the testplan. The Kafka Producer config is responsible to hold the connection information, which includes security and other properties required to talk to the broker.
The Kakfa Producer Sampler helps to send messages to the topic with the connection established using Config element.


> Right click on Test Plan -> Add -> Config Element -> Kafka Producer Config

> Provide a Variable name to export the connection object (Which will be used in Sampler element)

> Provide the Kafka connection configs (list of Brokers with comma separated)

> Provide a Client ID (Make it unique, to define where you sending the message from)

> Select the right security to connect to brokers (This will be completely based on how kafka security is defined)
```
For JAAS Security, You need to add the below key and value to the Additional Properties
Config key: sasl.jaas.config
Config value: org.apache.kafka.common.security.scram.ScramLoginModule required username="<USERNAME>" password="<PASSWORD>";
```

> Right click on Test Plan -> Add -> Sampler -> Kafka Producer Sampler

> Use the same Variable name which was defined in the config element

> Define the topic name where you want to send the message (*Case sensitive*)

> Kafka Message - The Original message which needs to be pushed to the topic

> Partition String (Optional) - This option helps you to post messages to particular partition by providing the partition number

> Message Headers (Optional) - This helps in adding headers to the messages which are being pushed (Supports more than one header)


## Read Message from a topic

To Consume/Read a message from kafka topic you need to add Consumer components to the testplan. The Kafka Consumer config is responsible to hold the connection information, which includes security and other properties required to talk to the broker.
The Kakfa Consumer Sampler helps to read messages from the topic with the connection established using Config element.

> Right click on Test Plan -> Add -> Config Element -> Kafka Consumer Config

> Provide a Variable name to export the connection object (Which will be used in Sampler element)

> Provide the Kafka connection configs (list of Brokers with comma separated)

> Provide a Group ID (Make it unique, to define the group your consumer belongs to)

> Define the topic name where you want to send the message (*Case sensitive*)

> No Of Messages to Poll - This allows you to define the number of messages to read within a request (Defaults to 1)

> Select the right security to connect to brokers (This will be completely based on how kafka security is defined)

> Auto Commit - This will set the offset as read, once the message is consumed

> Select the right security to connect to brokers (This will be completely based on how kafka security is defined)
```
For JAAS Security, You need to add the below key and value to the Additional Properties
Config key: sasl.jaas.config
Config value: org.apache.kafka.common.security.scram.ScramLoginModule required username="<USERNAME>" password="<PASSWORD>";
```

> Right click on Test Plan -> Add -> Sampler -> Kafka Consumer Sampler

> Use the same Variable name which was defined in the config element

> Poll timeout - This helps to set the polling timeout for consumer to read from topic (Defaults to 100 ms)

> Commit Type - Defines the Commti type (Sync/Async)

## Producer Properties
Supported Producer properties which can be added to Additional Properties field.


| Property | Available Options | Default | 
| ------ | ------ | ------ |
| key.serializer |  | 
| value.serializer |  |
| bootstrap.servers |  |
| buffer.memory |  |33554432
| compression.type | [none, gzip, snappy, lz4, zstd] | none
| retries |  |2147483647
| ssl.key.password |  |
| ssl.keystore.certificate.chain |  |
| ssl.keystore.key |  |
| ssl.keystore.location |  |
| ssl.keystore.password |  |
| ssl.truststore.certificates |  |
| ssl.truststore.location |  |
| ssl.truststore.password |  |
| batch.size |  |16384
| client.dns.lookup | [use_all_dns_ips, resolve_canonical_bootstrap_servers_only] | use_all_dns_ips |
| client.id |  | "" |
| connections.max.idle.ms |  | 540000 |
| delivery.timeout.ms |  |120000 | 
| linger.ms |  | 0 |
| max.block.ms |  | 60000 |
| max.request.size |  |1048576 |
| partitioner.class |  |null |
| partitioner.ignore.keys |  | false |
| receive.buffer.bytes |  |32768 |
| request.timeout.ms |  | 30000 |
| sasl.client.callback.handler.class |  | null |
| sasl.jaas.config |  |null |
| sasl.kerberos.service.name |  |null |
| sasl.login.callback.handler.class |  |null |
| sasl.login.class |  |null |
| sasl.mechanism |  |GSSAPI |
| sasl.oauthbearer.jwks.endpoint.url |  |null |
| sasl.oauthbearer.token.endpoint.url |  |null |
| security.protocol | [PLAINTEXT, SSL, SASL_PLAINTEXT, SASL_SSL] | PLAINTEXT |
| send.buffer.bytes |  |131072 |
| socket.connection.setup.timeout.max.ms |  |30000 | 
| socket.connection.setup.timeout.ms |  |10000 |
| ssl.enabled.protocols |  | TLSv1.2,TLSv1.3 |
| ssl.keystore.type |  |JKS |
| ssl.protocol |  |TLSv1.3 |
| ssl.provider |  |null|
| ssl.truststore.type |  |JKS|
| acks | [all, -1, 0, 1] | all|
| enable.idempotence |  |true |
| interceptor.classes |  |""|
| max.in.flight.requests.per.connection |  |5
| metadata.max.age.ms |  |300000 |
| metadata.max.idle.ms |  |300000 |
| metric.reporters |  |""|
| metrics.num.samples |  |2|
| metrics.recording.level | [INFO, DEBUG, TRACE] |INFO |
| metrics.sample.window.ms||30000 |
| partitioner.adaptive.partitioning.enable||true|

## Consumer Properties
| Property | Available Options | Default | 
| ------ | ------ | ------ |
| Dropbox | [plugins/dropbox/README.md][PlDb] |
| GitHub | [plugins/github/README.md][PlGh] |
| Google Drive | [plugins/googledrive/README.md][PlGd] |
| OneDrive | [plugins/onedrive/README.md][PlOd] |
| Medium | [plugins/medium/README.md][PlMe] |
| Google Analytics | [plugins/googleanalytics/README.md][PlGa] |

