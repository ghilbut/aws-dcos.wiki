# A. Ansible

## A-1. Create OpenVPN

```bash
# create ec2 instance
$ ansible-playbook -i inventories/platform/ -e zone={{zone}} openvpn-create.yml

# setup docker environment
$ ansible-playbook -i inventories/platform/ -e zone={{zone}} openvpn-docker.yml
```

## A-2. Remove OpenVPN

```bash
$ ansible-playbook -i inventories/platform/ -e zone={{zone}} openvpn-remove.yml
```

---

# B. Manual

---

# C. Install and Setup OpenVPN with Docker

## C-1. Install and Run OpenVPN

## C-2. Modify Server Configuration for Client