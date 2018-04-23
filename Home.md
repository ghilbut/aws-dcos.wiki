# VPC

---
---

# DC/OS Environment

## 01 DC/OS bootstarap server

```bash
```

## 02 DC/OS master agents

```bash
```

## 03 kafka cluster

```bash
```

## 04 metric aggregation

```bash
```

### 04-1 influxdb

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-dcos-influxdb.yml

# install influxdb on DC/OS agent
$ ansible-playbook -i inventories/{{zone}}/ dcos-influxdb.yml

# create database and users manually
$ docker run --rm -it influxdb:1.5.2 influx -host <hostname>
> CREATE DATABASE telegraf_system_v1
> USE telegraf_system_v1
> CREATE USER telegraf_system_v1 WITH PASSWORD '<password>'
> GRANT [READ,WRITE] ON "telegraf_system_v1" TO "telegraf_system_v1"
> CREATE USER telegraf_system_v1_reader WITH PASSWORD '<password>'
> GRANT READ ON "telegraf_system_v1_reader" TO "telegraf_system_v1_reader"
```

참고: [Authentication and authorization in InfluxDB](https://docs.influxdata.com/influxdb/v1.5/query_language/authentication_and_authorization/)

### 04-2 telegraf kafka consumers

```bash
$ ansible-playbook -i inventories/{{zone}}/ dcos-telegraf-consumer.yml
```

### 04-3 grafana

```bash
$ ansible-playbook -i inventories/{{zone}}/ dcos-grafana.yml
```

---

## 05 log aggregation
***


### 05-1 elasticsearch master + data + ingest nodes

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-es6-data.yml

# install elasticsearch
$ ansible-playbook -i inventories/{{zone}}/ es6-data.yml
```

### 05-2 elasticsearch coorninating nodes

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-es6-coord.yml

# install elasticsearch
$ ansible-playbook -i inventories/{{zone}}/ es6-coord.yml
```

### 05-3 kibana

``` bash
# install kibana on elasticsearch coordinating instances
$ ansible-playbook -i inventories/{{zone}}/ es6-coord-kibana.yml
```

### 05-4 logstash

``` bash
$ ansible-playbook -i inventories/{{zone}}/ es6-coord-logstash.yml
```

---

## 06 marathon-lb external

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-dcos-mlb-external.yml

# install marathon-lb grouped external on DC/OS agent
$ ansible-playbook -i inventories/{{zone}}/ dcos-mlb-external.yml
```

---

## 07 haproxy

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-haproxy.yml

# install marathon-lb grouped external on DC/OS agent
$ ansible-playbook -i inventories/{{zone}}/ haproxy.yml
```