IoT Stress Real-Time Detection
==============================

An IoT-based system for collecting, processing, storing, and visualizing real-time stress-related sensor data.

GET THE PROJECT
---------------

Clone the repository and enter the project directory:

    git clone https://gitlab.duthu.net/523h0114/iot-stress-real-time-detection.git
    cd iot-stress-real-time-detection

BUILD THE DOCKER IMAGES
-----------------------

Make sure Docker Engine or Docker Desktop is running. Build the Docker Compose images in every project cluster and in the application directory.

Download the ADARP dataset and put it in ./clusters/iot-devices/.

Before starting the IoT devices, make sure each iot-* directory has its assigned dataset folder available at data/Part .... These paths must match the host paths in clusters/iot-devices/docker-compose.yml (for example, ./iot-1/data/Part 101C).

Change the mounted volumes according to the path of the dataset.

EMQX CLUSTER

    cd clusters/emqx-cluster
    docker compose build
    cd ../..

IOT DEVICES CLUSTER

    cd clusters/iot-devices
    docker compose build
    cd ../..

KAFKA CLUSTER

    cd clusters/kafka-cluster
    docker compose build
    cd ../..

SPARK AND HADOOP CLUSTER

    cd clusters/spark-cluster
    docker compose build
    cd ../..

APPLICATION

    cd app
    docker compose build
    cd ..

SETTING UP
----------

KAFKA CLUSTER

    cd clusters/kafka-cluster
    docker compose up -d

Check if the Kafka Cluster is working, then:

    docker compose exec -it kafka-1 /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka-1:9092,kafka-2:9092 --create --topic signal --partitions 2
    docker compose exec -it kafka-1 /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka-1:9092,kafka-2:9092 --create --topic prediction

This CLI command creates two topics, signal and prediction, with the signal topic having two partitions.

HDFS

For HDFS, download essential files, including:

- modules.zip
- rf_final_model.joblib
- venv3.11.tar.gz

All are included in the repository; check for more information.

Create a new folder.

Extract the .zip file.

    docker compose exec -it namenode-1 sh
    hdfs dfs -mkdir -p /shared/
    hdfs dfs -mkdir -p /tmp/
    hdfs dfs -mkdir -p /analyses/

    hdfs dfs -put folder "/New Folder/*" /shared/

EMQX

Open the EMQX Dashboard.

Navigate to the Create Rule dashboard.

Copy this part into the SQL Editor section:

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

In the same dashboard, click Add Action.

Create a new Connector.

Choose a name for your Connector:

    Bootstrap Hosts: kafka-1:9092,kafka-2:9092
    Authentication: None
    Enable TLS: False

For Type of Action, choose Kafka Producer.

For Action, choose Create Action.

Choose a name for your Action.

Choose the previously created Connector.

    Message Key: ${partition_id}
    Messsage Timestamp: ${emqx_timestamp}

Click Save.

    cd clusters/iot-devices
    docker compose up -d

Check if anything works. If nothing happens, the dashboard will show the corresponding number of patients based on the number of IoT Devices declared.
