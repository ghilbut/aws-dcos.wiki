# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-dcos-master.yml

# install DC/OS master
$ ansible-playbook -i inventories/{{zone}}/ install-dcos-master.yml
```

---

# B. Manual