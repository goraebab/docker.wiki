# 2019.09.25

## jenkins 구축
1. docker pull jenkins
2. docker run -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

## jenkins plugin 수동 설치
1. jenkins 수동 파일 download
 -https://updates.jenkins-ci.org/download/plugins/
2. docker cp [host 파일경로] [container name]:[container 내부 경로] 사용하여 plugin 폴더에 파일 copy
3. restart

## 자바프로젝트 생성
1. Jenkins에서 프로젝트 소스를 받아와야 하는 부분이 있는데, 다른 그룹에서 할때까지 기다릴 수 없어서 임시로 프로젝트 생성
2. https://github.com/goraebab/test_project

# 2019.10.02

## maven 설치
1. http://maven.apache.org/  maven setup file down
2. maven setup file docker container에 copy
3. tar xvfz apache-maven-3.6.2.tar.gz : tar 풀기
4. .bash_profile 에 환경변수 설정
    MAVEN_HOME=/home/jenkins/apache-maven-3.6.2 (설치 경로)
    PATH=$PATH:$MAVEN_HOME/bin
    export MAVEN_HOME
5. source .bash_profile 
6. mvn -version



-----------------------------------------------