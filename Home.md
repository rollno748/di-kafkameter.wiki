Welcome to the di-kafkameter wiki!


## Producer Elements

Configure Kafka properties by Adding KafkaProducerConfig Element.

* Provide a variable name used to refer to this config's kafka producer client (Necessary to change if more than one kafka producer client is desired)
* Provide the list of kafka brokers (If you have more than one, provide it in comma separated format)
* Additional kafka client configs can be added to the producer by adding entries in AdditionalConfigs table. 
* Refer the list of additional kafka client configs which can be added to Kafka producer from the below Producer config properties section.

Add and Configure KafkaProducer Sampler to the thread group

* Provide a variable name of the kafka producer client to use (Same as one defined in a KafkaProducerConfig element)
* Provide the kafka topic to which the messages need to be posted
* Kafka Message key - key for the message to publish the message (empty for null keys)
* Kafka Message - Original message which needs to be posted
* Partition String (Optional) - You can target the posting of messages to particular partition by providing the partition number
* Message Headers (Optional) - You can add headers to the messages which are being posted (It's possible to add more than one header)

## Consumer Elements

Configure Kafka properties by Adding Kafka Consumer Config Element.

* Provide a variable name used to refer to this config's kafka consumer client (Necessary to change if more than one kafka producer client is desired)
* Provide the list of kafka brokers (If you have more than one, provide it in comma separated format)
* Provide the kafka topic - where you want to read the messages
* Additional kafka client configs can be added to the producer by adding entries in AdditionalConfigs table.
* Auto Commit - Boolean to enable commit setting for the messages read in the topic 
* Refer the wiki for connection configs.

Add and Configure Kafka Consumer Sampler to the thread group

* Provide a variable name of the kafka consumer client to use (Same as one defined in a Kafka Consumer Config element)
* Polling Wait time - You can override the default poll wait time by configuring here.
* Commit Type - You can choose between sync and Async commit types for the messages you have been reading using the consumer sampler


## Producer Properties

## Consumer Properties
