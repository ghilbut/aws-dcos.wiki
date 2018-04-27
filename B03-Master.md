# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{name}}/ -e zone={{zone}} ec2-dcos-master.yml

# install DC/OS master
$ ansible-playbook -i inventories/{{name}}/ -e zone={{zone}} install-dcos-master.yml
```

---

# B. Manual