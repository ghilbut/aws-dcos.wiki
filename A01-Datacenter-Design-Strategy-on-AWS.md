# A. AWS Regions and Availability Zones

AWS는 Region과 Availability Zone(이하 AZ)라는 개념으로 구성되어 있다. 구체적인 개념은 [공식문서](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)를 통해 확인한다. 다만, 앞으로의 내용을 위해 간단히 이야기 하자면, Region들은 논리적 네트워크 기준으로 완전히 격리된 지역별 데이터센터를 의미하며 AZ는 Region의 범위 안에서 고속의 네트워크망으로 연결된 물리적 위치 기준의 서로 다른 데이터센터이다. 예를 들면 Seoul(ap-northeast-2)은 서울을 거점으로 네트워크 상으로 완전히 격리된 하나의 단위가 되며, Seoul Region을 구성하기 위하여 두 개의 물리적인 데이터센터가 존재한다(상암과 일산에 존재한다는 이야기가 있었으나 확실하지는 않다). 이 두 데이터센터는 고속 네트워크망으로 연결되어 있으며 다른 Region들과는 격리되어 있다. AZ들은 물리적으로 다른 위치에 있기 때문에 같은 AZ 내부에서의 통신 대비 느리며 네트워크 단절의 위험이 있고 같은 Region이라도 서로 다른 AZ에 대하여 트래픽 비용이 과금된다(2018년 5월 3일 기준 $0.010/GB, [[참고](https://aws.amazon.com/ko/ec2/pricing/on-demand/)] **_데이터 전송_** 섹션).

# B. Early Business

초기 비지니스라는 것은 상황과 해석에 여러가지가 있을 수 있겠지만, 여기서는 물리적인 데이터센터 차원의 HA 구성이 필요하지 않은 수준까지 좀 넓은 범위를 말하겠다. 극초기의 비지니스라면 아마도 서버 한두대만으로 운영될 수도 있고 좀 더 성장하면 엘라스틱서치와 같은 클러스터를 지원하는 인프라를 운영할 수도 있다. 이러한 상황에서 종종 벌어지는 상황이 HA를 염두에 두고 복수의 AZ들에 클러스터의 구성 노드들을 분산하여 운영하기도 한다. 물론 이것이 100% 잘못된 설계라고 말할 수 없지만 대부분의 경우에는 좋지 못한 선택이다. 앞서 밝힌 바와 같이 서로 다른 AZ들은 물리적으로 다른 위치에 있으며, 서로 간의 네트워크 속도도 같은 AZ 내부에서보다 느리고, 같은 AZ 내부에서의 통신은 무료지만 서로 다른 AZ에 있는 시스템들이 주고 받는 트래픽은 유료이다. 일반적인 클러스터들이 Coordination, Sharding, Replication에 의존하여 무결성을 유지하기 때문에, 클러스터들을 서로 다른 AZ에 놓는 것은 성능과 안정성에서 좋지 못할 결과를 가져올 가능성이 높다.

   초기 비지니스라면 하나의 AZ에 모든 구성을 모으는 것이 여러 부분에서 효과적일 수 있다. 그리고 이런 설계는 만약 비지니스의 성장으로 인프라가 완전히 재구성되어야 할 때, 사용하지 않던 AZ와 함께 일시적인 Active-Backup 모델을 구성하여 무중단으로 전혀 다른 설계의 데이터센터로 확장해 갈 수 있다.

  만약, 클러스터를 분산배치 하는 것을 검토한다면 제일 처음으로 하나의 AZ가 완전히 다운되어도 나머지 AZ로만 비지니스가 운영될 수 있는지에 대해 검증해야 한다. 그렇지 않다면 몇몇 구성요소만 복수의 AZ에 분산 배치하는 것은 의미가 없다. 그리고 다수의 AZ가 서로의 영향 없이 동작 가능하면 이는 다음에 설명할 Active-Active 구성에 가깝다.

# C. Active-Avtive

일반적으로 대규모 서비스의 경우 Active-Backup 또는 Active-Active 모델을 도입하여 서로 다른 데이터센터에 동일한 형태의 시스템을 위치시키고 하나의 데이터센터에 문제가 생겼을 때에도 서비스에 장애가 일어나지 않는 방법을 채택한다. 그 중 대표적인 사례가 넷플릭스의 시스템들로 보통 캐시나 큐를 이용하여 3개의 AZ들에 3중화 된 형태로 시스템을 꾸리는 것을 여러 가지 발표 자료들을 통해 확인할 수 있다. 이러한 구성에서는 서로 다른 AZ들의 데이터가 일치하는지에 대한 무결성이 중요하다.

## C-1. Triple Availability Zones (Standard)

![3 availability zones](https://github.com/ghilbut/aws-dcos/blob/master/wiki/images/3-availability-zones.png)

## C-2. Double Availability Zones (Seoul / ap-northeast-2)

![2 availability zones](https://github.com/ghilbut/aws-dcos/blob/master/wiki/images/2-availability-zones.png)