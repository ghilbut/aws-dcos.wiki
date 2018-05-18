네트워크 환경을 만들기에 앞서 아래와 같은 경로와 이름으로 INI 파일을 하나 만든다.

**inventories/{role}/files/aws.ini**

파일의 내용은 아래와 같다.  
AWS에 VPC 환경과 EC2 인스턴스들을 만들수 있는 권한이 있는 AMI에 대한 키를 입력한다.  
해당 파일은 .gitignore에 의해 commit이 되지 않는다.  
비어있는 카테고리들은 이후 작업들을 통해서 자동으로 채워지게 된다.

```ini
[common]
cluster_name = { DC/OS main UI title }
domain_name  = { root domain of DC/OS environment }

[credential]
access_key = ********
secret_key = ********

[s3]
docker_registry = { bucket name to store private docker images }

[network]

[subnets]

[security_groups]

[openvpn]

```

EC2에 SSH로 접근하기 위한 키를 설정한다.

```bash
$ cp ~/Downloads/{role}.pem inventories/{role}/files/{role}.pem
```