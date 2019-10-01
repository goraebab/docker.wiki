## **2019-09-29**

###  **Docker Image**
> sonatype/nexus3
	 

### **Nexus 컨테이너 실행**

*포트 설정*

|  <center>포트</center> |  <center>용도</center>|
|:--------|:--------:|
|8081 | <center>Nexus접속</center> |
|8082 | <center>docker image (PULL/PUSH) </center> |

*볼륨 설정*
nexus official image 에서 user 를 200 으로 사용함
```bash
mkdir ~/nexus-data && sudo chown -R 200 ~/nexus-data
```

*실행*
```bash
docker run -d -p 8081:8081 -p 8082:8082 --name nexus -v /home/nexus-data:/nexus-data sonatype/nexus3
```
### **Nexus repository 셋팅**
*Docker Registry*

> Docker Image를 관리하는 프로젝트
- group : 여러개의 repository 를 묶음
- hosted : docker Registry
- proxy : docker hub 또는 사설 docker registry 캐시용도

![nexus_1](https://studystorage11.s3.ap-northeast-2.amazonaws.com/docker/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA+2019-09-29+%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE+3.58.56.png)

Name : docker-registry  
HTTP : 8082  
Enable Docker V1 API :  체크해야만 HTTP 통신이가능 v2는 https만 가능하기 때문에 v1을 사용  

### **Docker 설정 변경**
구축된 Nexus 저장소를 이용할 수 있도록 insecure-registry 옵션을 부여 해야함

*CentOS기준* 

/etc/docker/daemon.json
```bash
$ sudo mkdir -p /etc/docker
$ sudo vi /etc/docker/daemon.json
```
```javascript
{
    "insecure-registries": ["127.0.0.1:8082"]
}
```
*Mac 기준 *
![nexus_1](https://studystorage11.s3.ap-northeast-2.amazonaws.com/docker/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA+2019-09-29+%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE+4.11.27.png)

설정후 docker 재시작

### **Docker Registry Login**

```bash
docker login -u admin -p admin123 127.0.0.1:8082
```

### **Docker Image PUSH & PULL**

![nexus_1](https://studystorage11.s3.ap-northeast-2.amazonaws.com/docker/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA+2019-09-29+%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE+4.03.09.png)

1. Docker Hub에서 받은 Hello-world Image 태깅
2. Nexus 레파지토리 PUSH
3. Nexus 레파지토리에 담긴 Image PULL

![nexus_1](https://studystorage11.s3.ap-northeast-2.amazonaws.com/docker/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA+2019-09-29+%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE+3.59.27.png)



## NPM 레파지토리 만들어보기

NPM 레파지토리로 만들려면 다음과 같이 필요하다
https://blog.sonatype.com/using-nexus-3-as-your-repository-part-2-npm-packages

1. 개인용(npm-private)
2. 공식용(npm-registry)
3. 하나의 URL에서 개인, 공식용 저장소를 제공하는 그룹용 저장소(npm-group)

Create New Repository 에 가면, 각각 npm-private는 npm-hosted, npm-registry는 npm-proxy, 그룹은 그룹으로 만든 후, private와 hoted 를 모두 그룹핑
<img width="602" alt="스크린샷 2019-09-30 오전 8 57 08" src="https://user-images.githubusercontent.com/24363683/65841725-6efdc080-e360-11e9-8730-062c38c9a5e1.png">



테스트

```console
npm --registry http://0.0.0.0:8080/repository/npm-group/ install -g vue
```

```console
npm ERR! code E401
npm ERR! Unable to authenticate, need: BASIC realm="Sonatype Nexus Repository Manager"
```
![image](https://user-images.githubusercontent.com/24363683/65841916-6f975680-e362-11e9-84f1-392fc69fcbb3.png)

위와 같이 에러가 났을 경우, 넥서스로 가서 Security-Realm에
npm Bearer Token Realm
를 추가