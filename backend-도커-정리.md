# dibb-backend Docker 컨테이너 실행 가이드

이 문서는 Dockerfile을 사용하여 Spring 애플리케이션을 빌드하고, 이를 `dibb-backend`라는 이름의 컨테이너로 실행하는 방법을 설명합니다

## 0. 프로젝트 빌드

1. 프로젝트 빌드가 제대로 완료되었는지 확인
먼저, 프로젝트 빌드가 완료되어 JAR 파일이 생성되었는지 확인해야 합니다. 현재 경로에서 빌드를 수행하려면, Gradle 또는 Maven을 사용하여 프로젝트를 빌드해야 합니다.

Gradle 사용 시:

```bash
./gradlew build
```
테스트 없이 빌드
```bash
./gradlew clean build -x test
```

## 1. Docker 이미지를 빌드

Dockerfile이 있는 디렉터리에서 다음 명령어를 실행하여 이미지를 빌드

```bash
docker build -t dibb-backend .
```

이 명령어는 현재 디렉터리(.)에 있는 Dockerfile을 기반으로 dibb-backend라는 이미지를 생성

## 2. 이미지 빌드 확인

이미지를 성공적으로 빌드했는지 확인하려면 다음 명령어를 실행

```bash
docker images
```

이미지 목록에 dibb-backend가 포함되어 있어야 함

## 3. 컨테이너 실행

다음 명령어를 사용하여 dibb-backend 이미지를 기반으로 컨테이너를 실행

```bash
docker run -d -p 8080:8080 --name dibb-backend -e JAVA_OPTS="-Xms512m -Xmx1024m" dibb-backend
```

- d: 컨테이너를 백그라운드에서 실행
- p 8080:8080: 호스트의 8080 포트와 컨테이너의 8080 포트를 연결
- name dibb-backend: 컨테이너 이름을 dibb-backend로 설정
- 자바 힙메모리 지정 512mb ~ 1024mb

## 4. 실행 중인 컨테이너 확인

다음 명령어를 사용하여 실행 중인 컨테이너를 확인

```bash
docker ps
```

컨테이너 목록에 dibb-backend가 표시

## 5. 로그 확인

컨테이너가 정상적으로 작동하고 있는지 확인하기 위해 다음 명령어로 로그를 확인

```bash
docker logs dibb-backend
```

로그를 통해 애플리케이션이 정상적으로 시작되었는지 확인할 수 있음

## 6. 컨테이너 중지

컨테이너를 중지하려면 다음 명령어를 사용

```bash
docker stop dibb-backend
```

## 7. 컨테이너 제거 (선택 사항)

컨테이너를 더 이상 사용하지 않으려면 다음 명령어로 컨테이너를 삭제할 수 있음

```bash
docker rm dibb-backend
```

참고 사항

•환경 변수 설정: ENV spring.jwt.secret=s5GFED7YjUOFHe3K6jvVk2CalMUU//B2iOBpzSn/WqA=는 Dockerfile 내에서 환경 변수를 설정하는 부분

•포트 설정: Dockerfile에서 EXPOSE 8080은 컨테이너 내부에서 8080 포트를 열도록 설정하는 부분

