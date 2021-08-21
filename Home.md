# event-sourced-kstream

This is the companion code of my talk at Kafka Summit 2019, where I showed how to use Kafka Streams to implement event sourcing.

## Version 1.0.0
The version 1.0.0 is the classic version (commands are submitted via API and forwarded to the right node). This is actually the code I showed at the summit, ported to the most recent version of Kafka/Confluent libraries, as os August 21st 2018. 

## Version 2.0.0
The version 2.0.0 is the new version. The API is the same as version 1.0.0 but, in this version, the API returns immediately and a command is published on the command topic. The command is then processed, verifying with the current state (local state store) if it is applicable and an event is generated and published on a dedicated topic. This event is applied to the aggregate, and the updated state is published on the state topic, which fed the local state store.
