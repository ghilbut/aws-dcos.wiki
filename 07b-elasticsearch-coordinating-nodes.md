# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-es6-coord.yml

# install elasticsearch
$ ansible-playbook -i inventories/{{zone}}/ es6-coord.yml
```

---

# B. Manual