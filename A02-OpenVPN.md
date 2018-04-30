# A. Ansible

## A-1. Create OpenVPN

```bash
$ ansible-playbook -i inventories/platform/ -e zone={{zone}} openvpn-create.yml
$ ansible-playbook -i inventories/platform/ -e zone={{zone}} openvpn-docker.yml
```

## A-2. Remove OpenVPN

```bash
$ ansible-playbook -i inventories/platform/ -e zone={{zone}} openvpn-remove.yml
```

---

# B. Manual