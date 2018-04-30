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

## C-3. Install and Run Client

### C-3a. MaxOS X

* **Download OpenVPN client configuation**

```bash
scp -i files/{{ssh_key}} ubuntu@{{openvpn_public_ip}}:/home/ubuntu/{{name}}.ovpn ~/Downloads/{{name}}.ovpn
```

* **Download and run client application for MacOS X**

Tunnelblick ([Download](https://tunnelblick.net/))

* **before connect**

```text
$ netstat -nr -f inet
Routing tables

Internet:
Destination        Gateway            Flags        Refs      Use   Netif Expire
default            192.168.0.1        UGSc           21        5     en0
127                127.0.0.1          UCS             0        0     lo0
127.0.0.1          127.0.0.1          UH              3  5444443     lo0
169.254            link#5             UCS             0        0     en0
192.168.0          link#5             UCS             0        0     en0
192.168.0.1/32     link#5             UCS             1        0     en0
192.168.0.1        90:9f:33:4a:79:7e  UHLWIir        21     2627     en0   1163
192.168.0.111/32   link#5             UCS             1        0     en0
192.168.0.111      78:4f:43:60:7f:72  UHLWI           0        1     lo0
224.0.0/4          link#5             UmCS            2        0     en0
224.0.0.251        1:0:5e:0:0:fb      UHmLWI          0        0     en0
239.255.255.250    1:0:5e:7f:ff:fa    UHmLWI          0      372     en0
255.255.255.255/32 link#5             UCS             0        0     en0
```

* **after connected**

```text
$ netstat -nr -f inet
Routing tables

Internet:
Destination        Gateway            Flags        Refs      Use   Netif Expire
default            192.168.21.1       UGSc           39        3     en0
10                 192.168.255.5      UGSc            1        0   utun3
127                127.0.0.1          UCS             0        0     lo0
127.0.0.1          127.0.0.1          UH              4  5464157     lo0
169.254            link#5             UCS             0        0     en0
192.168.21         link#5             UCS             1        0     en0
192.168.21.1/32    link#5             UCS             1        0     en0
192.168.21.1       0:9:f:9:0:d        UHLWIir        41       61     en0   1191
192.168.21.64/32   link#5             UCS             0        0     en0
192.168.21.255     ff:ff:ff:ff:ff:ff  UHLWbI          0        1     en0
192.168.255.1/32   192.168.255.5      UGSc            0        0   utun3
192.168.255.5      192.168.255.6      UH              3        0   utun3
224.0.0/4          link#5             UmCS            2        0     en0
224.0.0.251        1:0:5e:0:0:fb      UHmLWI          0        0     en0
239.255.255.250    1:0:5e:7f:ff:fa    UHmLWI          0       12     en0
255.255.255.255/32 link#5             UCS             0        0     en0
```

* **check validation**

```bash
$ ssh -i files/{{ssh_key}} ubuntu@{openvpn_private_ip}
```