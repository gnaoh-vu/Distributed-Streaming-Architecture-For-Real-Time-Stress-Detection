# IoT Stress Real-Time Detection

An IoT-based system for collecting, processing, storing, and visualizing real-time stress-related sensor data.

## Get the project

Clone the repository and enter the project directory:

```bash
git clone https://gitlab.duthu.net/523h0114/iot-stress-real-time-detection.git
cd iot-stress-real-time-detection
```

## Build the Docker images

Make sure Docker Engine or Docker Desktop is running. Build the Docker Compose images in every project cluster and in the application directory.

Download ADARP Dataset, put them in ./clusters/iot-devices/

Before starting the IoT devices, make sure each `iot-*` directory has its assigned dataset folder available at `data/Part ...`. These paths must match the host paths in `clusters/iot-devices/docker-compose.yml` (for example, `./iot-1/data/Part 101C`).

Change the mounted volumes according to the path of the dataset.

### EMQX cluster

```bash
cd clusters/emqx-cluster
docker compose build
cd ../..
```

### IoT devices cluster

```bash
cd clusters/iot-devices
docker compose build
cd ../..
```

### Kafka cluster

```bash
cd clusters/kafka-cluster
docker compose build
cd ../..
```

### Spark and Hadoop cluster

```bash
cd clusters/spark-cluster
docker compose build
cd ../..
```

### Application

```bash
cd app
docker compose build
cd ..
```

## Setting up

### Kafka Cluster

```bash
cd clusters/kafka-cluster
docker compose up -d
```

Check if the Kafka Cluster is working, then

```bash
docker compose exec -it kafka-1 /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka-1:9092,kafka-2:9092 --create --topic signal --partitions 2
docker compose exec -it kafka-1 /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka-1:9092,kafka-2:9092 --create --topic prediction
```

This CLI command create two topics, signal and prediction, with topic signal has two partitions

### HDFS

For HDFS, download esstential files, includes:

- modules.zip
- rf_final_model.joblib
- venv3.11.tar.gz

All includes in repo, check for more information

Created a New Folder

Extract the .zip file

```bash
docker compose exec -it namenode-1 sh
hdfs dfs -mkdir -p /shared/
hdfs dfs -mkdir -p /tmp/
hdfs dfs -mkdir -p /analyses/

hdfs dfs -put folder "/New Folder/*" /shared/
```

### EMQX

Open EMQX Dashboard.

Navigate in Create Rule Dashboard.

Copy this part in SQL Editor section:

```sql
SELECT
  int(int(clientid) / 6) AS partition_id,
  clientid as patient_id,
  payload.eda as eda,
  payload.ibi as ibi,
  payload.src_ts as src_ts,
  timestamp as emqx_timestamp,
  payload.timestamp as timestamp
FROM
  "sensors/+"
```

In the same dashboard, click Add Action.

Create a new Connector.

Choose a Name for your Connector:

```text
Bootstrap Hosts: kafka-1:9092,kafka-2:9092
Authentication: None
Enable TLS: False
```

Type of Action, choose Kafka Producer

Action, choose Create Action

Choose a Name for your Action

Choose the previously created Connector

```text
Message Key: ${partition_id}
Messsage Timestamp: ${emqx_timestamp}
```

Click Save

```bash
cd clusters/iot-devices
docker compose up -d
```

Check if anything works, if nothing happened, the dashboard will show correspond number of patients based on the number of IoT Devices declared.


