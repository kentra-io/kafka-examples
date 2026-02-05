# About

Example use of Jikkou in a docker container to declaratively provision a Kafka topic and schema for local docker-compose setups.

[Jikkou GitHub repo](https://github.com/streamthoughts/jikkou)

Also in this repository:
- Kafka 4.1
- Confluent Schema Registry 8.1.1
- Kafbat-ui 1.4.2

## How to run
```bash
make all
```
Open [Kafbat-UI](http://localhost:8090)

Enjoy the [provisioned Topic](http://localhost:8090/ui/clusters/local-docker-kafka/all-topics)

Enjoy the [provisioned Schema](http://localhost:8090/ui/clusters/local-docker-kafka/schemas)