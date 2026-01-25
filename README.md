# HERSS AI Framework (herssAI)

Node-RED와 같은 플로우 기반 프레임워크를 목표로 하는 **herssAI**의 초기 설계/프로토타입 스펙입니다.
이 저장소는 제조 현장 안전을 위한 데이터 수집 → 검증 → AI 추론 → 위험 예측 → 대응 자동화 → 운영 시스템 연동까지의
전체 파이프라인을 모듈화하고, BPM 기반 업무 절차로 통합하는 것을 목표로 합니다.

## 목표
- 작업자 위치/행위/작업내용, 안전 취약 작업을 AI로 지원
- 제조 공정용 기계·장비 운용 사고 사전 감지 및 비상 대응
- 제조 현장 누출/충돌/폭발 등 위험성 AI 추론·예측
- 수집 데이터 정확성/품질 보장을 위한 오류 식별 학습데이터 검증
- 안전작업허가, 변경관리, 위험성평가 등 안전 프로세스의 AI 예측 및 자동화
- 화학물질 반응성/누출 위험도 예측과 안전 코칭 콘텐츠 자동 생성
- 안전·환경·물류·물리보안 전 영역 통합 BPM 기반 제조안전 통합 시스템
- 기 운용 중인 제조 운영시스템과 실시간 연동/통합
- 2차 연도 프로토타입, 3차 연도 현장 실증

## 디렉터리 구조
```
framework/
  flows/                # 플로우 정의 및 샘플
  modules/              # 기능 모듈 스펙
  config/               # 정량 지표 및 환경 설정
  integration/          # 외부 시스템 연동 스펙
  bpm/                  # BPM 템플릿/프로세스 정의
packages/               # 모노레포 워크스페이스
  client/               # 프론트엔드(Next.js, React Flow, TailwindCSS, Shadcn UI)
  server/               # 백엔드 런타임(Node.js, NestJS, Socket.io)
  ai-engine/            # AI 서비스(Python, FastAPI, LangChain)
```

## 빠른 개념도
1) **Data Ingestion**: 센서/영상/IoT/운영시스템/PLC/SCADA
2) **Data Validation**: 품질 검증, 오류 식별 학습데이터 검증
3) **AI Inference**: 행동/위험 상황 분류, 위험 예측
4) **Risk Engine**: 위험 스코어링, 알림/대응 트리거
5) **BPM Orchestrator**: 인명/설비/공정 대응 프로세스 실행
6) **Integration Hub**: MES/ERP/CMMS/안전관리 시스템 연동

자세한 설계는 `framework/` 하위 문서를 참고하세요.
