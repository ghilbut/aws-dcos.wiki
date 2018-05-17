# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{name}}/ -e zone={{zone}} ec2-ci-server.yml
```

---

# B. Manual

## B-1. AWS EC2 Configurations

> 1. AMI 선택 (Choose AMI)
>     * AWS Marketplace
>     * CentOS 7 (x86_64) - with Updates HVM
> 2. 인스턴스 유형 선택 (Choose Instance Type)
>     * m5.xlarge
> 3. 인스턴스 구성 (Configure Instance)
>     * Number of instances: 1
>     * Network: {{ vpc }}
>     * Subnet: {{ public subnet }}
>     * Auto-assign Public IP: Disable
>     * Network interfaces
>       * Primary IP: {{ private ip address }}
> 4. 스토리지 추가 (Add Storage)
>     * Size: 128 (GiB)
>     * Delete on Termination: yes
> 5. 태그 추가 (Add Tags)
>     * Name: ec2-{{ zone }}-ci-server
>     * organization: {{ organization }}
>     * owner: {{ owner }}
> 6. 보안그룹 구성 (Configure Security Group)
>     * Select an existing security group
>       * {{ private security group }}
> 7. 검토 (Review)
>     * press **Launch**
>
> Select a key pair
>   * Choose an existing key pair
>     * {{ key name }}
>   * press Launch Instance

## B-2. Install Base Environment

### [[install docker | C00-Common#1-install-docker]]

### install java

### install telegraf