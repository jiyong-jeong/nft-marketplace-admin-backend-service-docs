# nft-marketplace-admin-backend-service-docs

어드민 백엔드(NestJS) 서비스 구조 문서.

## 구조

- NestJS (`src/`, `test/`)
- TypeORM (`ormconfig.ts`, `migrations/`)
- Docker + Jenkins CI
- Webpack HMR 설정 (`webpack-hmr.config.js`) — 개발 서버 hot reload

## 특징

- 내부 운영용 API — 사용자 트래픽 없음
- HMR 로 개발 이터레이션 속도 확보
