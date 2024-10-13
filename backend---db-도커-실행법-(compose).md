아래는 `docker-compose`를 사용하여 프로젝트를 실행하는 방법을 정리한 `.md` 파일입니다. `.env` 파일을 활용하여 환경 변수를 관리하는 방법도 포함하였습니다.

---

# Docker Compose 실행 방법 정리

---

## 1. Docker 설치

- [Docker Desktop 다운로드](https://www.docker.com/products/docker-desktop) 

---

## 2. .env 파일 설정

프로젝트에 필요한 환경 변수를 관리하기 위해 `.env` 파일을 생성합니다. 민감한 정보는 Git에 포함되지 않도록 `.gitignore`에 추가되어 있으며, 각자의 환경에 맞는 값을 입력합니다.

### .env.example 파일

`.env.example` 파일을 참고하여 `.env` 파일을 생성합니다.

위 예시 파일을 참고하여 `.env` 파일을 생성하고, 실제 값을 입력합니다.

```bash
cp .env.example .env
```

---

## 3. 프로젝트 디렉토리로 이동

터미널에서 프로젝트 루트 디렉토리로 이동합니다.

```bash
cd backend
```

---

## 4. Docker Compose를 사용하여 이미지 빌드 및 컨테이너 실행

`docker-compose-stable.yml` 파일을 사용하여 모든 서비스를 빌드하고 실행합니다. 이 명령어는 `docker-compose-stable.yml` 파일에 정의된 모든 서비스의 이미지를 빌드하고, 컨테이너를 실행합니다.

```bash
docker-compose -f docker-compose-stable.yml up --build
```

빌드 및 실행이 완료되면 터미널에 로그가 표시되고, 서비스가 시작됩니다.

---

## 5. 서비스 확인 및 접근

### 백엔드 서비스
- 백엔드 서비스는 호스트 머신의 포트 8081에 매핑되어 있으며, 브라우저나 API 클라이언트를 통해 `http://localhost:8081`로 접근할 수 있습니다.

### 데이터베이스
- MySQL 데이터베이스는 호스트 머신의 포트 3308에 매핑되어 있습니다. MySQL 클라이언트 도구를 사용하여 `localhost:3308`로 접속할 수 있습니다.

---


## 7. 컨테이너 종료 및 기타 명령어

### 컨테이너 종료
컨테이너 실행 후 종료하려면 터미널에서 `Ctrl + C`를 입력합니다.

### 백그라운드에서 실행 중인 컨테이너 종료
실행 중인 컨테이너를 강제로 종료하려면 아래 명령어를 사용하여 실행 중인 컨테이너 목록을 확인합니다.

```bash
docker ps
```

컨테이너 ID를 확인한 후 아래 명령어로 종료합니다.

```bash
docker stop <컨테이너_ID>
```

### 전체 서비스 중지 및 컨테이너 삭제
Docker Compose로 실행 중인 모든 서비스를 중지하고 삭제하려면 아래 명령어를 사용합니다.

```bash
docker-compose -f docker-compose-stable.yml down
```

---

## 스크린샷
테스트 결과 이상 무

### docker desktop (window10)
![image](https://github.com/user-attachments/assets/3d2e2059-1d94-4f1f-af7b-de718f70d8c9)

http://localhost:8081/swagger-ui/index.html#/default/post_api_admin_login

### Swagger
![image](https://github.com/user-attachments/assets/2619bc51-a141-416f-a3d8-288e35c61e6d)


---

## 주의 사항

- 8081 포트 사용

