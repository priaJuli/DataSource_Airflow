# Create Kafka Topic

docker exec -it kafka-broker 
/opt/kafka/bin/kafka-topics.sh --create --topic transactions_raw --bootstrap-server kafka:9092 --command-config /etc/kafka/secrets/client.properties --partitions 3 --replication-factor 1

/opt/kafka/bin/kafka-topics.sh --create --topic test --bootstrap-server kafka:9092 --command-config /etc/kafka/secrets/client.properties --partitions 3 --replication-factor 1

# Delete topic

/opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --command-config /etc/kafka/secrets/client.properties  --delete --topic test

/opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --command-config /etc/kafka/secrets/client.properties  --delete --topic transactions_raw

# List Topics

docker exec -it kafka-broker /opt/kafka/bin/kafka-topics.sh --list --bootstrap-server kafka:9092 --command-config /etc/kafka/secrets/client.properties


/opt/kafka/bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list kafka:9092 --topic test --time -1


# Send Messages

docker exec -it kafka-broker
 /opt/kafka/bin/kafka-console-producer.sh --topic transactions --bootstrap-server kafka:9092


# Read Messages

docker exec -it kafka-broker
 /opt/kafka/bin/kafka-console-consumer.sh --topic transactions --bootstrap-server kafka:9092 --from-beginning    