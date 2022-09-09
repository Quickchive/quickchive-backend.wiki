## deploy.sh
> ec2 인스턴스 내에 스크립트 파일 생성
```sh
# !/bin/bash
docker ps -a | grep quickchive_backend:latest | awk '{print$1}' | xargs -t -I % docker rm -f % && docker image ls | grep quickchive | awk '{print$3}' | xargs -I % docker rmi %
cd ~ubuntu && docker-compose up -d
```
기존 컨테이너 삭제, 이미지 삭제 후
docker-compose up 실행