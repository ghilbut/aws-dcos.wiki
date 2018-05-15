아래의 그림은 **Seoul Region(ap-northeast-2)**을 기준으로 작성한 것이다. Seoul Region은 다른 지역과 달리 a와 c 두 개의 존만이 존재한다. 따라서 두 개의 Active Zone을 구성하는 것으로 상정하여 기본적인 DMZ과 Private, Protected Zone을 배치하고 IGW 및 NAT 구성을 위한 Network Zone, Kafka와 Elasticsearch의 Scale-out 시 IP 주소를 연속적으로 가져가기 용이하게 각각에 대한 별도의 Zone을 배치하였다. 

![ip address map](https://github.com/ghilbut/aws-dcos/blob/master/wiki/images/ip-address-map.png)

# A. Protected Zone

DC/OS bootstrap와 DC/OS master를 비롯하여 Jenkins, Docker Registry 등 관리 도구와 CI/CD 구성요소들을 배치한다.

# B. Elasticsearch Zone

Elasticsearch Cluster를 구성한다.

# C. Kafka Zone

Kafka Broker들을 구성한다.

# D. Network Zone

IGW와 NAT, OpenVPN 등 네크워크 구성 요소들을 구성한다.

# E. Private Zone

대부분의 서버 구성요소들을 이곳에 배치한다. 외부 네트워크와 격리 상태를 유지한다.

# F. DMZ Zone

로드밸런서와 같이 외부 네트워크와 직접적으로 접촉하는 서버 구성요소들을 배치한다. 이곳에 배치되는 서버들에는 Public IP가 부여된다.