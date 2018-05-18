# 1. Requirement

---
---

# 2. Installation
## 2-A. Ansible

---

## 2-B. Manual

### 2-B-1. Docker Registry

#### 2-B-1a. config.yml

AWS에서 Docker Registry를 사용하기 위하여 S3를 Storage로 사용한다. 아래의 내용은 Docker Registry 구동을 위한 간략한 설정이며, 더 자세한 내용은 [Docker Registry Configuration Manual](https://docs.docker.com/registry/configuration/) 페이지를 확인한다.

```yaml
version: 0.1
log:
  level: debug
  formatter: text
  fields:
    service: registry
    environment: production
storage:
  s3:
    accesskey: {{ AWS access key ID }}
    secretkey: {{ AWS secret access key }}
    region:    {{ region }}
    bucket:    {{ bucket name }}
    chunksize: 419430400
    rootdirectory: {{ root path of bucket }}
  delete:
    enabled: true
http:
  addr: 0.0.0.0:5000
  debug:
    addr: 0.0.0.0:5001
```

위 내용에는 포함하지 않았으나 Redis를 캐시로 사용하여 HA를 할 수 있다.

#### 2-B-1b. Json to deploy on DC/OS marathon

docker-registry는 S3에 저장하는 도커 이미지 정보 이외에 persist한 저장소를 필요로 하지 않는다. 따라서 config.yml 파일만 동일한 내용으로 유지할 수 있다면, 다른 서비스들과 같이 자유롭게 배포할 수 있다. 기본적으로 config.yml 파일을 포함하여 private 도커 이미지를 만드는 것을 생각할 수 있지만, 아직 docker registry가 없는 상태에서는 private repository가 존재하지 않으며 S3에 접근 권한이 있는 config.yml 파일이 도커 이미지에 포함되어 public repository에 업로드 되는 것은 위험한 일이다. 따라서 marathon의 **fetch** 기능을 이용하여 config.yml 파일을 http로 다운로드 가능한 private 저장소에 저장하여 제공 받도록 한다.

아래 내용에는 fetch 기능을 이용하여 도커가 동작하기 전에 config.yml 파일을 받아서 volume binding 기능으로 config.yml 파일을 읽는 내용을 포함한다. cache 기능을 비활성화 한다면 설정 내용의 변화에 따라 파일을 재업로드하고 서비스를 리스타트하는 것으로 변경 사항을 적용할 수 있다.

config.yml 파일을 작성했으면, 파일을 http로 서빙 받을 수 있는 적당한 위치에 업로드 한 후, 아래의 내용으로 DC/OS에 서비스를 등록한다.

```javascript
{
  "id": "docker-registry",
  "instances": 1,
  "cpus": 2,
  "mem":  8096,
  "container": {
    "docker": {
      "forcePullImage": false,
      "image": "registry:2.6.2",
      "network": "BRIDGE",
      "portMappings": [
        {
          "name": "api",
          "containerPort": 5000,
          "protocol": "tcp"
        },
        {
          "name": "debug",
          "containerPort": 5001,
          "protocol": "tcp"
        }
      ],
      "privileged": false
    },
    "type": "DOCKER",
    "volumes": [
      {
        "containerPath": "/etc/docker/registry/config.yml",
        "hostPath":      "docker-registry/config.yml",
        "mode":          "RO"
      }
    ]
  },
  "healthChecks": [
    {
      "gracePeriodSeconds": 300,
      "ignoreHttp1xx": true,
      "intervalSeconds": 1,
      "maxConsecutiveFailures": 3,
      "path": "/",
      "portIndex": 0,
      "protocol": "HTTP",
      "timeoutSeconds": 10
    }
  ],
  "maxLaunchDelaySeconds": 10,
  "upgradeStrategy": {
    "maximumOverCapacity": 1.0,
    "minimumHealthCapacity": 1.0
  },
  "taskKillGracePeriodSeconds": 60,
  "fetch": [
    {
      "uri":        "http://{{ path/to/config.yml }}",
      "executable": false,
      "extract":    false,
      "cache":      false,
      "destPath":   "docker-registry/config.yml"
    }
  ],
  "labels": {
    "HAPROXY_GROUP":     "external",
    "HAPROXY_0_ENABLED": "true",
    "HAPROXY_0_VHOST":   "{{ domain name }}",
    "HAPROXY_0_PATH":    "-i /v1 /v2"
  }
}
```

docker registry를 동작시킨 후 지속적인 모니터링을 통해 cpu와 memory를 확인한다. docker registry는 도커 이미지를 중계하는데 생각보다 메모리를 많이 사용한다. 경험적으로 무거운 Java Application 이미지들의 Push/Pull에 대하여 8GB도 빡빡했다.

### 2-B-2. Docker Registry Web

docker registry는 도커 이미지의 Push/Pull을 지원하는 API 서버이다. 때문에 이미지를 조회하고 삭제하는 등의 조작을 위해서는 별도의 UI 서비스가 필요하다. 속도가 느리고 기능이 만족스럽지는 않지만, 현재 가장 쓸만한 오픈소스 시스템은 **doker-registry-web**([github](https://github.com/mkuchin/docker-registry-web)/[docker hub](https://hub.docker.com/r/hyper/docker-registry-web/))이다.

docker-registry-web은 config.yml을 통해 설정하기도 하지만, 필요한 기본적인 내용은 시스템 환경 변수 또는 실행 파라미터로 충분히 세팅이 가능하다. 아래는 DC/OS에서 동작하기 위한 설정 파일이다. 아래 내용만으로 충분히 잘 동작한다.

```javascript
{
  "id": "/docker-registry-web",
  "instances": 1,
  "cpus": 1,
  "mem":  4096,
  "env": {
    "REGISTRY_URL":      "https://{{ domain name }}/v2",
    "REGISTRY_NAME":     "{{ domain name }}",
    "REGISTRY_READONLY": "false"
  },
  "container": {
    "docker": {
      "forcePullImage": false,
      "image": "hyper/docker-registry-web:v0.1.2",
      "network": "BRIDGE",
      "portMappings": [
        {
          "name":          "http",
          "containerPort": 8080,
          "hostPort":      0,
          "protocol":      "tcp"
        }
      ],
      "privileged": false
    },
    "type": "DOCKER"
  },
  "healthChecks": [
    {
      "gracePeriodSeconds": 600,
      "ignoreHttp1xx": true,
      "intervalSeconds": 1,
      "maxConsecutiveFailures": 3,
      "path": "/",
      "portIndex": 0,
      "protocol": "HTTP",
      "timeoutSeconds": 60
    }
  ],
  "maxLaunchDelaySeconds": 180,
  "upgradeStrategy": {
    "maximumOverCapacity": 0,
    "minimumHealthCapacity": 0
  },
  "taskKillGracePeriodSeconds": 30,
  "labels": {
    "HAPROXY_GROUP":     "external",
    "HAPROXY_0_ENABLED": "true",
    "HAPROXY_0_VHOST":   "{{ domain name }}"
  },
  "dependencies": [
    "/docker-registry"
  ]
}
```

다만, 주의할 점 하나는 프로젝트가 Tomcat에서 동작하는 Java Web Application임에도 불구하고 프로젝트 페이지에서 JVM_OPTS에 대한 설명이 부족하다. 힙사이즈가 2GB인 것으로 파악되는데, 처음에 설명이 따로 없어서 메모리를 1~2GB를 설정했다가 Marathon-LB의 health check는 통과하는데 Marathon에서는 health check 실패로 거듭 재시작을 하는 바람에 시간을 많이 낭비했다. Marathon-LB와 달리 Marathon은 메모리 스왑 등 좀 더 많은 상태 체크를 통하여 health 여부를 판별하는 것 같다.

---
---

# 3. HTTPS 적용

docker push/pull은 https 위에서 동작하며, http를 지원하려면 각각의 local 환경마다 옵션을 변경해 주어야 한다.  