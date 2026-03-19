# Prototype Worker WIKI

`prototype-worker`는 **비동기 작업을 처리하는 워커 서비스**입니다.

이 프로젝트는 `prototype-next-app`에서 발행한 메시지를 구독하여 실제 작업을 처리하고, 데이터베이스에 결과를 저장합니다.

## 주요 기능

- **작업 처리 워커**: 비동기 작업(Job) 처리
- **설비 이벤트 워커**: 설비 관련 이벤트 처리
- **메시지 큐 지원**: Kafka, RabbitMQ 지원
- **Prisma 연동**: 메인 프로젝트와 동일한 데이터베이스 스키마 사용

## 빠른 시작

```bash
# 개발 모드 실행
npm run dev

# 특정 워커만 실행
npm run worker:job
npm run worker:equipment
```