# A. Ansible

## A-1. Create VPC Environment

```bash
$ ansible-playbook -i inventories/{{role}}/ vpc-create.yml
```

## A-3. Remove VPC Environment

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{role}}/ vpc-remove.yml
```

---

# B. Manual