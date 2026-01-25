# herssAI Framework 설계

본 프레임워크는 **Node-RED** 방식의 *플로우 기반 오케스트레이션*과 **BPM 기반 운영 프로세스**를 결합해,
제조 안전 전 영역의 위험 감지/예측/대응을 통합합니다.

## 핵심 개념
- **Flow Canvas**: 수집 → 검증 → 추론 → 예측 → 대응을 그래프 형태로 연결.
- **BPM Orchestration**: 위험 유형별 대응 절차를 프로세스로 정의.
- **AI Safety Services**: 위험 예측, 사고 유형 분류, 이상 탐지.

## 주요 모듈
- `modules/ingestion.md`: 멀티 소스 데이터 수집 및 스트리밍
- `modules/validation.md`: 오류 식별, 품질 보장
- `modules/inference.md`: 위험 유형 분류/예측
- `modules/response.md`: 알림, 비상 대응, 작업 중지
- `modules/integration.md`: MES/ERP/CMMS/보안시스템 연동
- `modules/ai_workflow.md`: 업무 프로세스/허가/변경관리/코칭/화학/평가/학습데이터 도구

## 산출물
- **플로우 스키마**: `flows/flow.schema.json`
- **샘플 플로우**: `flows/sample.flow.json`
- **정량 지표**: `config/metrics.yaml`
- **BPM 템플릿**: `bpm/incident_response.md`
