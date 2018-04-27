# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{name}}/ -e zone={{zone}} ec2-kafka.yml

# install DC/OS master
$ ansible-playbook -i inventories/{{name}}/ -e zone={{zone}} install-kafka.yml
```

---

# B. Manual

---

# C. Create Topics

```bash
# create topic named telefraf-system-v1
$ kafka-topics.sh --create --partitions 2 --replication-factor 3 --topic telegraf-system-v1 --zookeeper 10.0.0.250:2181/kafka/default

# create topic named telefraf-infra-v1
$ kafka-topics.sh --create --partitions 2 --replication-factor 3 --topic telegraf-infra-v1 --zookeeper 10.0.0.250:2181/kafka/default

# create topic named filebeat-dcos-v1
$ kafka-topics.sh --create --partitions 2 --replication-factor 3 --topic filebeat-dcos-v1 --zookeeper 10.0.0.250:2181/kafka/default
```