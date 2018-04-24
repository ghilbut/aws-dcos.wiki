# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-haproxy.yml

# install marathon-lb grouped external on DC/OS agent
$ ansible-playbook -i inventories/{{zone}}/ haproxy.yml
```

---

# B. Manual