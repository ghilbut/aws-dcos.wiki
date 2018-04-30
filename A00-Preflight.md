네트워크 환경을 만들기에 앞서 아래와 같은 경로와 이름으로 INI 파일을 하나 만듭니다.

**inventories/{{role}}/files/aws.ini**

파일의 내용은 아래와 같습니다.  
AWS에 VPC 환경과 EC2 인스턴스들을 만들수 있는 권한이 있는 AMI에 대한 키를 입력합니다.  
해당 파일은 .gitignore에 의해 commit이 되지 않습니다.  
비어있는 카테고리들은 이후 작업들을 통해서 자동으로 채워지게 됩니다.

```ini
[credential]
access_key = ********
secret_key = ********

[network]

[subnets]

[security_groups]

[openvpn]

```