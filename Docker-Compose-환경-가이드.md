# Docker Compose 환경 가이드

## 환경별 용도

### 개발 환경 (docker-compose-dev.yml)
- 로컬 개발 시 사용
- 실시간 코드 변경 반영 (Hot Reload)
- 환경변수 직접 명시
- 포트: Backend(8082), DB(3307)

### 안정 환경 (docker-compose-stable.yml)
- QA/스테이징 테스트용
- 환경변수 외부 파일 사용 (.env)
- 프로덕션 환경과 유사한 설정
- 포트: Backend(8081), DB(3308)

## 주요 명령어 (개발 환경 기준)

### 초기 설정
```bash
# 전체 초기화
docker-compose -f docker-compose-dev.yml down -v
docker system prune -a --volumes

# 새로 빌드 및 실행
docker-compose -f docker-compose-dev.yml up --build
```

### 일상적인 개발
```bash
# 실행
docker-compose -f docker-compose-dev.yml up -d

# 로그 확인
docker-compose -f docker-compose-dev.yml logs -f

# 중지
docker-compose -f docker-compose-dev.yml down
```

### 문제 해결
```bash
# 상태 확인
docker-compose -f docker-compose-dev.yml ps

# 재시작
docker-compose -f docker-compose-dev.yml restart

# 특정 서비스만 재시작
docker-compose -f docker-compose-dev.yml restart backend
```

## 권장 사항
- 로컬 개발 시 dev 환경 사용
- 테스트/QA 시 stable 환경 사용
- 문제 발생 시 로그 먼저 확인