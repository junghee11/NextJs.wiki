1. Docker 설치

docker 설치 및 실행
```
sudo apt-get update

sudo apt-get install -y docker.io docker-compose

sudo systemctl start docker
sudo systemctl enable docker
```

현재 사용자를 docker 그룹에 추가
```
sudo usermod -aG docker $USER
newgrp docker
```

필요시) Git 설치 (git --version 으로 확인)

`sudo apt-get install git -y`

프로젝트 클론

`git clone https://github.com/junghee11/NextJs.git`

env 파일 추가
```
cd NextJs
nano .env
```

EC2 보안 그룹 설정 (인바운드 규칙 추가)
- 3000 port 등..

docker-compose 사용 배포
개발)
```
docker-compose --profile dev up
# 로그 확인
docker-compose logs -f nextjs-dev
# 서버 중지
docker-compose --profile dev down
```

프로덕션)
```
docker-compose --profile prod up -d

# 로그 확인
docker-compose logs -f nextjs-prod

# 컨테이너 상태 확인
docker-compose ps
```

배포 업데이트 시
```
git pull origin master
docker-compose --profile prod down
docker-compose --profile prod up -d --build
```