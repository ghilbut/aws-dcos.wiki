# A. Ansible

## A-1. InfluxDB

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

## A-2. Telegraf Kafka Consumer

```bash
$ ansible-playbook -i inventories/{{zone}}/ dcos-telegraf-consumer.yml
```

## A-3. Grafana

```bash
$ ansible-playbook -i inventories/{{zone}}/ dcos-grafana.yml
```

---

# B. Manual

## B-1. InfluxDB

## B-2. Telegraf Kafka Consumer

## B-3. Grafana