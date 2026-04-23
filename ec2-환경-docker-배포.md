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