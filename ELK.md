## Version
* elasticsearch : 7.3.1  
* logstash : 7.3.1  
* kibana : 7.3.1  
  
## ELK 설치 실습  
* git 클론  
  - git clone https://github.com/deviantony/docker-elk.git  
* 설치 파일 하위 경로  
  
* docker 컴포즈 실행  
  - docker-compose up -d  

* 실행중 xpack 관련오류 발생시 아래와 같이 elasticsearch.yml 설정에 xpack 관련설정 false로 해결  
xpack.security.enabled: false  
xpack.monitoring.enabled: false  
xpack.ml.enabled: false  
xpack.graph.enabled: false  
xpack.watcher.enabled: false  
  

## Application Log 경로
* /var/log
