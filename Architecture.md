# Architecture

이 쪽은 Frontend, Backend, 데이터 저장소와 외부 AI 서비스 사이의 경계를 설명합니다. 배포 Workflow의 세부 단계는 [[배포와 CI CD]]에 정리합니다.

```text
Browser ──▶ CloudFront ──▶ S3 (React SPA)
                │
                └─ /api ──▶ ALB ──▶ Elastic Beanstalk (FastAPI)
                                         ├─▶ RDS PostgreSQL
                                         ├─▶ Pinecone
                                         ├─▶ OpenAI
                                         └─▶ LangSmith (선택)
```

그림으로 보려면 [구성도](https://raw.githubusercontent.com/youneedpython/chatbot-law-production/main/docs/images/system_overview.png)와 [AWS Architecture](https://raw.githubusercontent.com/youneedpython/chatbot-law-production/main/docs/images/aws_architecture.png)를 엽니다.

| 층 | 구성 | 맡은 일 |
|---|---|---|
| 화면 | React / Vite | 질문 입력, 답변과 인용 표시 |
| API | FastAPI | Chat, History, Health 요청 처리 |
| Service | LangChain / OpenAI / Pinecone | 검색과 답변 생성 |
| 저장 | SQLAlchemy / Alembic / PostgreSQL | 세션과 메시지 영속화 |
| 정적 배포 | S3 / CloudFront | Frontend 파일 제공 |
| 동적 배포 | Elastic Beanstalk / ALB | Backend 실행과 요청 분산 |

### 설계에서 정한 것

**정적 Frontend와 동적 API를 분리합니다.** Frontend는 S3와 CloudFront에서 제공하고 API는 ALB와 Elastic Beanstalk에서 처리해 각 요청의 책임 범위를 나눕니다.

## 요청이 지나가는 길

1. Browser가 CloudFront에서 SPA를 받습니다.
2. SPA가 같은 CloudFront 주소의 `/api/*`를 호출하고, CloudFront가 이 경로를 ALB로 넘깁니다(`CHANGELOG.md` v0.4.2).
3. FastAPI가 세션 메시지를 저장하고 RAG Service를 호출합니다.
4. RAG Service가 Pinecone과 OpenAI를 사용해 답변을 만듭니다.
5. API가 답변과 출처를 반환하고 Assistant 메시지를 저장합니다.

## 환경

| 환경 | 주소 또는 구성 | 상태 |
|---|---|---|
| Local | `http://localhost:8000`, `http://localhost:5173` | 문서와 설정으로 확인 |
| Production API | CloudFront와 ALB 경로 | 실제 주소는 확인 필요 |
| Production DB | AWS RDS PostgreSQL | 구성 문서로 확인 |
