# packages/server

## 기술 스택
- Node.js
- NestJS
- Socket.io

## 주요 기능
- 런타임 엔진
- 노드 레지스트리
- 데이터 스트림 이벤트 버스

## 초기 구성 제안
- `src/runtime`: 플로우 실행 엔진
- `src/registry`: 노드/플러그인 레지스트리
- `src/events`: 이벤트 버스 및 스트림 처리
- `src/api`: 플로우 관리 API
