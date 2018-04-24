# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-dcos-bootstrap.yml

# install DC/OS bootstrap
$ ansible-playbook -i inventories/{{zone}}/ dcos-bootstrap.yml
```

---

# B. Manual