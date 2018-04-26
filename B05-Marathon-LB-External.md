# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-dcos-mlb-external.yml

# install marathon-lb grouped external on DC/OS agent
$ ansible-playbook -i inventories/{{zone}}/ install-dcos-mlb-external.yml
```

---

# B. Manual