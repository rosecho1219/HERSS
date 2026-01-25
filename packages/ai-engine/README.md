# packages/ai-engine

## 기술 스택
- Python
- FastAPI
- LangChain (Orchestration)

## 주요 기능
- AI 에이전트 오케스트레이션
- 위험도 예측 모델
- 생성형 AI(LLM) 연동
- CFD 시뮬레이션 인터페이스

## 초기 구성 제안
- `app/api`: FastAPI 엔드포인트
- `app/orchestration`: LangChain 기반 오케스트레이션
- `app/models`: 위험 예측/분류 모델
- `app/simulations`: CFD 시뮬레이션 연동 어댑터
