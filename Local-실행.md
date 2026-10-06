# Local 실행

이 쪽은 Backend와 Frontend를 Local에서 실행하는 순서를 설명합니다. 원본 절차는 기존 [Local-Development](https://github.com/youneedpython/chatbot-law-production/wiki/Local-Development)에 있습니다.

## 준비

- Python `3.11.x`
- Node.js `18.x` 또는 `20.x` 이상
- Git
- `OPENAI_API_KEY`
- RAG를 사용할 경우 `PINECONE_API_KEY`

## Backend

```bash
cd backend
python -m venv venv
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

Windows PowerShell에서는 `.\venv\Scripts\Activate.ps1`로 가상환경을 활성화할 수 있습니다. `.env`에는 최소한 `OPENAI_API_KEY`와 `DATABASE_URL`을 설정합니다.

## Frontend

```bash
cd frontend
npm ci
npm run dev
```

## 검증

```bash
curl http://localhost:8000/health
cd backend
pytest -v
```

Backend 실행 위치가 `backend`가 아니면 `ModuleNotFoundError`가 발생할 수 있습니다. Frontend에서 404가 발생하면 Backend가 `8000`번 포트에서 실행 중인지 확인합니다.

## Local에서 확인하지 않은 것

이 문서 작성 시점에는 의존성 설치와 실제 서버 실행을 다시 수행하지 않았습니다. 이 문서의 실행 가능 여부는 별도 Local 검증이 필요합니다.
