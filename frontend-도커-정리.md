# Docker 실행 방법 정리

---

## 1. Docker 설치

- [Docker Desktop 다운로드](https://www.docker.com/products/docker-desktop)

---

## 2. 프로젝트 디렉토리로 이동

터미널에서 프로젝트 루트 디렉토리로 이동

```bash
cd frontend
```

---

## 3. Docker 이미지 빌드

Dockerfile을 기준으로 이미지를 빌드 이 명령어는 `dibb-frontend`라는 이름으로 이미지를 생성

```bash
docker build -t dibb-frontend .
```

빌드가 완료되면 Docker 이미지를 확인할 수 있음

```bash
docker images
```

---

## 4. Docker 컨테이너 실행

이미지를 실행하기 위해 아래 명령어를 입력 컨테이너의 포트 3000을 호스트 머신의 포트 3000에 매핑하여 브라우저에서 애플리케이션에 접근 가능하도록 설정

```bash
docker run -p 3000:3000 dibb-frontend
```

이후 브라우저에서 `http://localhost:3000`에 접속하여 애플리케이션을 확인

---

## 5. 실시간 코드 반영을 위한 방법 (Optional)

로컬에서 코드를 수정할 때마다 Docker 컨테이너를 다시 빌드하지 않고 실시간으로 반영되게 하려면 `-v` 옵션을 사용하여 로컬 디렉토리를 컨테이너에 마운트

```bash
docker run -p 3000:3000 -v $(pwd):/usr/src/app dibb-frontend
```

이 명령어는 로컬에서 파일을 수정할 때 Docker 컨테이너에서도 즉시 반영되도록 설정

---

## 6. 종료 및 기타 명령어

컨테이너 실행 후 종료하려면 터미널에서 `Ctrl + C`를 입력 백그라운드에서 실행 중인 컨테이너를 강제로 종료하려면 아래 명령어를 사용

```bash
docker ps
```

실행 중인 컨테이너 목록에서 해당 컨테이너 ID를 찾은 후 종료

```bash
docker stop <컨테이너_ID>
```

---

## 스크린샷
테스트 결과 이상 무
<img width="1094" alt="image" src="https://github.com/user-attachments/assets/a7b1fab3-1803-4b18-a500-2bd9af1dae94">

<img width="1128" alt="image" src="https://github.com/user-attachments/assets/b22ba701-0c5d-4e31-abd5-aac338460d59">

## 각자 로컬환경에서 테스트 필요
