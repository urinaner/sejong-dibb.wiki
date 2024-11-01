소스 파일이 업데이트된 후 Docker 컨테이너를 업데이트하는 방법을 단계별로 설명하겠습니다:

1. **기존 컨테이너 중지 및 제거**
```bash
# 실행 중인 컨테이너 중지 및 제거
docker-compose -f docker-compose-stable.yml down
```

2. **Docker 이미지 재빌드**

a. 전체 서비스 재빌드:
```bash
# 캐시를 무시하고 전체 재빌드
docker-compose -f docker-compose-stable.yml build --no-cache

# 또는 캐시를 사용하여 빌드
docker-compose -f docker-compose-stable.yml build
```

b. 특정 서비스만 재빌드:
```bash
# 특정 서비스만 재빌드 (예: backend 서비스)
docker-compose -f docker-compose-stable.yml build backend
```

3. **새로운 컨테이너 실행**
```bash
# 새로 빌드된 이미지로 컨테이너 시작
docker-compose -f docker-compose-stable.yml up -d
```

4. **한 번에 실행하는 방법**
```bash
# 중지, 재빌드, 시작을 한 번에 실행
docker-compose -f docker-compose-stable.yml down && docker-compose -f docker-compose-stable.yml build --no-cache && docker-compose -f docker-compose-stable.yml up -d
```

5. **개발 중 실시간 업데이트를 위한 볼륨 마운트 설정**
```yaml
# docker-compose-stable.yml
services:
  backend:
    volumes:
      - ./:/app  # 로컬 소스 코드를 컨테이너의 /app 디렉토리에 마운트
    ...
```

6. **로그 확인**
```bash
# 전체 서비스 로그 확인
docker-compose -f docker-compose-stable.yml logs -f

# 특정 서비스 로그 확인
docker-compose -f docker-compose-stable.yml logs -f backend
```

**추가 팁:**

1. **자동 재시작 설정**
```yaml
# docker-compose-stable.yml
services:
  backend:
    restart: unless-stopped  # 컨테이너 크래시 시 자동 재시작
    ...
```

2. **개발 환경에서의 핫 리로드 설정**
```yaml
# docker-compose-stable.yml
services:
  backend:
    command: npm run dev  # 개발 모드로 실행
    volumes:
      - ./:/app
      - /app/node_modules  # node_modules는 컨테이너 내부 것 사용
    ...
```

3. **캐시 관리**
```bash
# 사용하지 않는 이미지, 컨테이너, 볼륨 정리
docker system prune -a --volumes
```

4. **환경별 설정**
```bash
# 개발 환경
docker-compose -f docker-compose-stable.yml -f docker-compose.dev.yml up -d

# 운영 환경
docker-compose -f docker-compose-stable.yml -f docker-compose.prod.yml up -d
```

5. **변경 사항 확인**
```bash
# 컨테이너 상태 확인
docker ps

# 컨테이너 상세 정보 확인
docker inspect <container_id>
```
