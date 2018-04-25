# A. Ansible

---

# B. Manual

---

# C. Create Topic

```bash
# create topic named telefraf-system-v1
$ kafka-topics.sh --create --partitions 2 --replication-factor 3 --topic telefraf-system-v1 --zookeeper 10.0.0.250:2181/kafka/default

# create topic named filebeat-dcos-v1
$ kafka-topics.sh --create --partitions 2 --replication-factor 3 --topic filebeat-dcos-v1 --zookeeper 10.0.0.250:2181/kafka/default
# 
```