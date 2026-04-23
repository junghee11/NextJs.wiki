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
cd nextjs-frontend
cd nextjs-frontend
```
