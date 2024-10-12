# Docker 이미지 공유 방법

프론트엔드 로컬 환경에서 Docker 이미지를 빌드할 때 많은 오류가 발생한다면, 백엔드에서 빌드한 Docker 이미지를 받아 사용하는 것이 가능. 

백엔드에서 빌드한 이미지를 받아 사용할 수 있는 방법에는 두 가지 주요 방법

## 1. Docker 이미지 파일로 전달 받기 (Export/Import)

### 이미지 Export (백엔드 측)
백엔드에서 Docker 이미지를 파일로 내보내어 전달하는 방법임

```bash
docker save -o backend_image.tar <이미지 이름>:<태그>
```

이 명령은 `backend_image.tar`라는 파일로 Docker 이미지를 저장함. 이 파일을 프론트엔드 개발자에게 전달하면 됨

### 이미지 Import (프론트엔드 측)
전달받은 이미지 파일을 로컬 Docker 환경에 가져와서 사용할 수 있음

```bash
docker load -i backend_image.tar
```

이 명령을 실행하면 Docker 이미지가 로컬 환경에 로드되며, `docker images` 명령으로 이미지를 확인할 수 있음

## 2. Docker Registry 사용하기 (예: Docker Hub 또는 Private Registry)

### 이미지 푸시 (백엔드 측)
백엔드 개발자가 Docker Hub 또는 프라이빗 레지스트리에 이미지를 푸시하여 프론트엔드 개발자가 해당 이미지를 가져올 수 있도록 설정할 수 있음

```bash
docker tag <이미지 이름>:<태그> <레지스트리 URL>/<이미지 이름>:<태그>
docker push <레지스트리 URL>/<이미지 이름>:<태그>
```

예를 들어, Docker Hub에 푸시하는 경우:

```bash
docker tag backend_image:latest username/backend_image:latest
docker push username/backend_image:latest
```

### 이미지 Pull (프론트엔드 측)
백엔드에서 이미지를 푸시하면, 프론트엔드 개발자는 Docker Registry에서 이미지를 가져와 사용할 수 있음

```bash
docker pull <레지스트리 URL>/<이미지 이름>:<태그>
```

예를 들어, Docker Hub에서 가져오는 경우:

```bash
docker pull username/backend_image:latest
```

---

두 방법 모두 Docker 이미지를 공유하는 데 매우 유용하며, 특히 이미지가 자주 업데이트되거나 여러 팀원 간 공유해야 하는 경우 Docker Registry를 활용하는 것이 더 편리. 
```