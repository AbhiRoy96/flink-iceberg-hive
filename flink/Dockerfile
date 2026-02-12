FROM flink:1.20.3-scala_2.12-java17
LABEL org.opencontainers.image.source https://github.com/AbhiRoy96/flink-iceberg-hive

WORKDIR /opt/flink

# Set up Hive config (create conf directory if needed)
RUN mkdir -p ./conf
COPY conf/hive-site.xml ./conf/hive-site.xml

# Pre-seed the SQL history
COPY flink-sql-history /root/.flink-sql-history

# Enable SQL Client to find the job manager when running it from this image
# In Flink 1.20+, the config file is in /opt/flink/conf/config.yaml
RUN if [ -f ./conf/flink-conf.yaml ]; then \
        sed -i "s/jobmanager.rpc.address: localhost/jobmanager.rpc.address: flink-jobmanager/g" ./conf/flink-conf.yaml; \
    elif [ -f ./conf/config.yaml ]; then \
        sed -i "s/jobmanager.rpc.address: localhost/jobmanager.rpc.address: flink-jobmanager/g" ./conf/config.yaml; \
    fi

# Install required dependencies
RUN apt-get update && \
    apt-get install -y vim lnav && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN echo "Add Flink S3 Plugin" && \
    mkdir -p ./plugins/s3-fs-hadoop && \
    cp ./opt/flink-s3-fs-hadoop-1.20.3.jar ./plugins/s3-fs-hadoop/

RUN echo "-> Install JARs: Flink's Hive connector" && \
    mkdir -p ./lib/hive && \
    curl https://repo1.maven.org/maven2/org/apache/flink/flink-sql-connector-hive-3.1.3_2.12/1.20.0/flink-sql-connector-hive-3.1.3_2.12-1.20.0.jar -o ./lib/hive/flink-sql-connector-hive-3.1.3_2.12-1.20.0.jar

RUN echo "-> Install JARs: Dependencies for Iceberg" && \
    mkdir -p ./lib/iceberg && \
    curl https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-flink-runtime-1.20/1.7.1/iceberg-flink-runtime-1.20-1.7.1.jar -o ./lib/iceberg/iceberg-flink-runtime-1.20-1.7.1.jar

RUN echo "-> Install JARs: AWS / Hadoop S3" && \
    mkdir -p ./lib/aws && \
    curl https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-aws/3.3.4/hadoop-aws-3.3.4.jar -o ./lib/aws/hadoop-aws-3.3.4.jar && \
    curl https://repo1.maven.org/maven2/com/amazonaws/aws-java-sdk-bundle/1.12.778/aws-java-sdk-bundle-1.12.778.jar -o ./lib/aws/aws-java-sdk-bundle-1.12.778.jar

RUN echo "-> Install JARs: Hadoop" && \
    mkdir -p ./lib/hadoop && \
    curl https://repo1.maven.org/maven2/org/apache/commons/commons-configuration2/2.8.0/commons-configuration2-2.8.0.jar -o ./lib/hadoop/commons-configuration2-2.8.0.jar && \
    curl https://repo1.maven.org/maven2/commons-logging/commons-logging/1.2/commons-logging-1.2.jar -o ./lib/hadoop/commons-logging-1.2.jar && \
    curl https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-auth/3.3.4/hadoop-auth-3.3.4.jar -o ./lib/hadoop/hadoop-auth-3.3.4.jar && \
    curl https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-common/3.3.4/hadoop-common-3.3.4.jar -o ./lib/hadoop/hadoop-common-3.3.4.jar && \
    curl https://repo1.maven.org/maven2/org/apache/hadoop/thirdparty/hadoop-shaded-guava/1.1.1/hadoop-shaded-guava-1.1.1.jar -o ./lib/hadoop/hadoop-shaded-guava-1.1.1.jar && \
    curl https://repo1.maven.org/maven2/org/codehaus/woodstox/stax2-api/4.2.1/stax2-api-4.2.1.jar -o ./lib/hadoop/stax2-api-4.2.1.jar && \
    curl https://repo1.maven.org/maven2/com/fasterxml/woodstox/woodstox-core/6.4.0/woodstox-core-6.4.0.jar -o ./lib/hadoop/woodstox-core-6.4.0.jar && \
    curl https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-hdfs-client/3.3.4/hadoop-hdfs-client-3.3.4.jar -o ./lib/hadoop/hadoop-hdfs-client-3.3.4.jar && \
    curl https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-mapreduce-client-core/3.3.4/hadoop-mapreduce-client-core-3.3.4.jar -o ./lib/hadoop/hadoop-mapreduce-client-core-3.3.4.jar

CMD ["bash", "-c", "./bin/start-cluster.sh && sleep infinity"]