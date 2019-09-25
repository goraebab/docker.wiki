# 2019.09.25

## jenkins 구축
1. docker pull jenkins
2. docker run -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

## jenkins plugin 수동 설치
1. jenkins 수동 파일 download
 -https://updates.jenkins-ci.org/download/plugins/
2. docker cp [host 파일경로] [container name]:[container 내부 경로] 사용하여 plugin 폴더에 파일 copy
3. restart

## Jenkins에서 프로젝트 소스를 받아와야 하는 부분이 있어서, 임시로 자바프로젝트 생성
1. https://github.com/goraebab/test_project



-----------------------------------------------