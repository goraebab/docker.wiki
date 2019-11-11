## Version
* elasticsearch : 7.3.1  
* logstash : 7.3.1  
* kibana : 7.3.1  
  
## ELK 설치 실습  
* git 클론  
```
 git clone https://github.com/deviantony/docker-elk.git  
```

## docker 이미지 생성 
* docker build 
  - 공식홈에 있는 image를 pull 받아 내가 설정한 config 들로 다시 build를 진행해 image를 생성

```
docker-compose build
```

* docker 컴포즈 실행  
```
docker-compose up -d  
```

* 실행중 xpack 관련오류 발생시 아래와 같이 elasticsearch.yml 설정에 xpack 관련설정 false로 해결  
  - xpack : 클러스터를 보호하기위해 사용. 설정을 false 시 자격 증명을 사용하지 않음

```
xpack.security.enabled: false  
xpack.monitoring.enabled: false  
xpack.ml.enabled: false  
xpack.graph.enabled: false  
xpack.watcher.enabled: false  
```

## Application Log 경로
```
/var/log
```