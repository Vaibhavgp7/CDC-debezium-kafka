## Debezium + Kafka CDC
This project demonstrates a real-time Change Data Capture (CDC) pipeline using Debezium and Kafka to stream MySQL database changes. It utilizes Docker Compose to orchestrate MySQL, Zookeeper, Kafka, and Kafka Connect for asynchronous, log-based data synchronization.

## Running locally
To run the project, run
`docker-compose up -d`

Send the database config file to kafka connector
`bash send_connector.sh `

## Adding more tables
To add more tables into streaming process you need to add it into `table.include.list` in the config file.

## Removing columns (filtering)
To remove a column from streaming change the parameter `column.exclude.list` in config file. 

## Useful commands
Inside kafka container:
- `kafka-topics --bootstrap-server=localhost:9092 --list`: List all Kafka topics 
- `kafka-console-consumer --bootstrap-server localhost:9092 --topic dbserver1.inventory.customers —from-beginning`: Consume messages from a topic


The Debezium message in kafka after insert and update
![Confluent kafka ui](Kafka_msg.png)
