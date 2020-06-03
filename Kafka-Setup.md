NOTES:
## ------------------------------------------------------
## Zookeeper
## ------------------------------------------------------
Connection string for Confluent Kafka:
  idaas-kafka-oss-cp-zookeeper-0.idaas-kafka-oss-cp-zookeeper-headless:2181,idaas-kafka-oss-cp-zookeeper-1.idaas-kafka-oss-cp-zookeeper-headless:2181,...

To connect from a client pod:
```
1. Deploy a zookeeper client pod with configuration:

    apiVersion: v1
    kind: Pod
    metadata:
      name: zookeeper-client
      namespace: default
    spec:
      containers:
      - name: zookeeper-client
        image: confluentinc/cp-zookeeper:5.5.0
        command:
          - sh
          - -c
          - "exec tail -f /dev/null"

2. Log into the Pod

  kubectl exec -it zookeeper-client -- /bin/bash

3. Use zookeeper-shell to connect in the zookeeper-client Pod:

  zookeeper-shell idaas-kafka-oss-cp-zookeeper:2181

4. Explore with zookeeper commands, for example:

  # Gives the list of active brokers
  ls /brokers/ids

  # Gives the list of topics
  ls /brokers/topics

  # Gives more detailed information of the broker id '0'
  get /brokers/ids/0## ------------------------------------------------------
## Kafka
## ------------------------------------------------------
To connect from a client pod:

1. Deploy a kafka client pod with configuration:

    apiVersion: v1
    kind: Pod
    metadata:
      name: kafka-client
      namespace: default
    spec:
      containers:
      - name: kafka-client
        image: confluentinc/cp-enterprise-kafka:5.5.0
        command:
          - sh
          - -c
          - "exec tail -f /dev/null"
kubectl run kafka-client --image=confluentinc/cp-enterprise-kafka:5.5.0 --command "sh -c exec tail -f /dev/null"

2. Log into the Pod

kubectl exec -it kafka-client-1 -- /bin/bash
kubectl exec -it shell-demo -- /bin/bash

3. Explore with kafka commands:

  # Create the topic
  kafka-topics --zookeeper idaas-kafka-oss-cp-zookeeper-headless:2181 --topic idaas-kafka-oss-topic --create --partitions 1 --replication-factor 1 --if-not-exists

  # Create a message
MESSAGE="Today is: `date -u`"

  # Produce a test message to the topic
echo "$MESSAGE" | kafka-console-producer --broker-list idaas-kafka-oss-cp-kafka-headless:9092 --topic idaas-kafka-oss-topic

  # Consume a test message from the topic
kafka-console-consumer --bootstrap-server idaas-kafka-oss-cp-kafka-headless:9092 --topic idaas-kafka-oss-topic --from-beginning --timeout-ms 2000 --max-messages 1   | grep "$MESSAGE"
kafka-console-consumer --bootstrap-server idaas-kafka-oss-cp-kafka-headless:9092 --topic idaas-kafka-oss-topic --from-beginning 

```
helm upgrade -i kafdrop chart --set image.tag=latest \
    --set kafka.brokerConnect=kafka-oss-cp-kafka-headless:9092 \
    --set server.servlet.contextPath="/" \
    --set cmdArgs="--message.format=AVRO --schemaregistry.connect=http://idaas-kafka-oss-cp-schema-registry:8081" \ #optional
    --set jvm.opts="-Xms32M -Xmx64M"
