# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/{{zone}}/ ec2-haproxy.yml

# install marathon-lb grouped external on DC/OS agent
$ ansible-playbook -i inventories/{{zone}}/ haproxy.yml
```

---

# B. Manual

## B-1. AWS EC2 Configurations

> 1. AMI 선택 (Choose AMI)
>     * AWS Marketplace
>     * CentOS 7 (x86_64) - with Updates HVM
>       * ami-995cf3f7
> 2. 인스턴스 유형 선택 (Choose Instance Type)
>     * t2.small
> 3. 인스턴스 구성 (Configure Instance)
>     * Number of instances: 1
>     * Network: vpc-platform
>     * Subnet: subnet-platform-mgmt-0a
>     * T2 Unlimited: Enable
>     * Network interfaces
>       * Primary IP: 10.0.0.249
> 4. 스토리지 추가 (Add Storage)
>     * Size: 16 (GiB)
>     * Delete on Termination: yes
> 5. 태그 추가 (Add Tags)
>     * Name: ec2-dcos-bootstrap-a
>     * organization: platform
>     * owner: ghilbut
> 6. 보안그룹 구성 (Configure Security Group)
>     * Select an existing security group
>     * platform-private
> 7. 검토 (Review)
>     * press Launch
>
> Select a key pair
>   * Choose an existing key pair
>     * platform
>   * press Launch Instance
