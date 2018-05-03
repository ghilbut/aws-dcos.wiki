# A. AWS Regions and Availability Zones

AWS는 Region과 Availability Zone(이하 AZ)라는 개념으로 구성되어 있다. 구체적인 개념은 [공식문서](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)를 통해 확인한다. 다만, 앞으로의 내용을 위해 간단히 이야기 하자면, Region들은 논리적 네트워크 기준으로 완전히 격리된 지역별 데이터센터를 의미하며 AZ는 Region의 범위 안에서 고속의 네트워크망으로 연결된 물리적 위치 기준의 서로 다른 데이터센터이다. 예를 들면 Seoul(ap-northeast-2)은 서울을 거점으로 네트워크 상으로 완전히 격리된 하나의 단위가 되며, Seoul Region을 구성하기 위하여 두 개의 물리적인 데이터센터가 존재한다(상암과 일산에 존재한다는 이야기가 있었으나 확실하지는 않다). 이 두 데이터센터는 고속 네트워크망으로 연결되어 있으며 다른 Region들과는 격리되어 있다. AZ는 물리적으로 다른 위치에 있기 때문에 같은 Zone 내부에서의 통신 대비 느리며 네트워크 단절의 위험이 있고 같은 Region이라도 서로 다른 Zone에 대하여 트래픽 비용이 과금된다(2018년 5월 3일 기준 $0.010/GB, [[참고](https://aws.amazon.com/ko/ec2/pricing/on-demand/)] **_데이터 전송_** 섹션).

# B. Early Business

# C. Active-Avtive

## C-1. Triple Availability Zones (Standard)

![3 availability zones](https://github.com/ghilbut/aws-dcos/blob/master/wiki/images/3-availability-zones.png)

## C-2. Double Availability Zones (Seoul / ap-northeast-2)

![2 availability zones](https://github.com/ghilbut/aws-dcos/blob/master/wiki/images/2-availability-zones.png)