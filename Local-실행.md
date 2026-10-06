# Local 실행

이 쪽은 Backend와 Frontend를 Local에서 실행하는 순서를 설명합니다. 원본 절차는 기존 [Local-Development](https://github.com/youneedpython/chatbot-law-production/wiki/Local-Development)에 있습니다.

## 준비

- Python `3.11.x`
- Node.js `20.19` 이상 또는 `22.12` 이상 (Vite 7 요구 조건, CI는 Node.js 20)
- Git
- `OPENAI_API_KEY`: 없으면 Backend가 시작되지 않습니다
- `PINECONE_API_KEY`와 법령이 적재된 Pinecone Index(기본 이름 `chatbot-law-dev`): 없으면 Backend는 시작되지만 질문에 답하지 못합니다

## 1. Backend

```bash
cd backend
cp .env.example .env                      # 아래 표의 값 입력
python -m venv venv
source venv/Scripts/activate              # Windows Git Bash
pip install -r requirements.txt
python -m app.init_db                     # SQLite 파일(dev.db)에 Table 생성
uvicorn app.main:app --reload --port 8000 # http://localhost:8000
```

`backend/.env`에는 예시 파일에 없는 값 두 개를 더 넣어야 검색이 됩니다.

| 변수 | 값 | 이유 |
|---|---|---|
| `OPENAI_API_KEY`, `PINECONE_API_KEY` | 본인 Key | 필수 |
| `PINECONE_NAMESPACE` | `law-docs` | 법령 Vector가 이 Namespace에 있습니다. 기본값(빈 값)이면 검색 결과가 0건입니다 |
| `OPENAI_EMBEDDING_MODEL` | `text-embedding-3-large` | Index가 3072차원입니다. 기본값 `text-embedding-3-small`(1536차원)과 맞지 않습니다 |
| `LANGCHAIN_TRACING_V2` | `false` | `LANGSMITH_API_KEY` 없이 `true`로 두면 요청마다 인증 오류 Log가 남습니다 |

가상환경 활성화 명령은 환경에 따라 다릅니다.

| 환경 | 명령 |
|---|---|
| Windows Git Bash | `source venv/Scripts/activate` |
| Windows PowerShell | `.env\Scripts\Activate.ps1` |
| macOS / Linux | `source venv/bin/activate` |

## 2. Frontend

```bash
cd frontend
cp .env.example .env                      # VITE_API_BASE_URL=/api (Vite Proxy가 Backend로 전달)
npm ci
npm run dev                               # http://localhost:5173
```

`frontend/src/api/client.js`는 `VITE_API_BASE_URL`을 기본값 없이 사용하므로 `frontend/.env`가 반드시 있어야 합니다. `vite.config.js`의 Proxy가 `/api`를 `http://localhost:8000`으로 넘깁니다.

## 3. 검증

```bash
curl http://localhost:8000/health         # {"status":"ok","service":"chatbot-law-prod"}
cd backend
pytest -v                                 # Smoke Test 1개
```

`http://localhost:5173`에서 질문을 보내 답변이 오는지 확인합니다.

## 자주 만나는 문제

| 증상 | 원인과 해결 |
|---|---|
| Frontend 요청 주소가 `undefined/chat/...`로 나감 | `frontend/.env`가 없습니다. `frontend/.env.example`을 복사하고 `npm run dev`를 다시 실행합니다 |
| `VITE_API_BASE_URL`을 `http://localhost:8000`으로 두었더니 요청이 실패함 | 경로에 `/api`가 빠져 404가 되고, Backend의 CORS 허용 대상(CloudFront 주소)도 아닙니다. `/api`로 둡니다. 예시 파일의 값도 2026-10-06에 `/api`로 고쳤습니다 |
| `alembic upgrade head`가 SQLite에서 실패함 | Migration이 PostgreSQL 전용 문법(`plpgsql` Trigger)을 씁니다. Local SQLite에서는 `python -m app.init_db`로 Table을 만듭니다 |
| 답변은 오는데 `sources`가 비어 있음 | `PINECONE_NAMESPACE`가 `law-docs`가 아닙니다. Backend Log의 `Retrieved 0 documents`로 확인합니다 |
| Git Bash에서 `VITE_API_BASE_URL=/api npm run dev`로 실행하면 요청이 `file:///C:/Program Files/Git/api/...`로 나감 | Git Bash가 `/api`를 Windows 경로로 바꿉니다. 환경변수 대신 `frontend/.env` 파일에 적습니다 |
| `ModuleNotFoundError` | Backend 명령을 `backend` 폴더 밖에서 실행했습니다 |
| Frontend에서 Proxy 오류 | Backend가 `8000`번 포트에서 실행 중인지 확인합니다 |

## 실행 확인

2026-10-06에 Windows 10, Python 3.11.6, Node.js 24.21.0에서 위 순서로 실행해 질문과 답변, 조항 인용 표시까지 확인했습니다. macOS / Linux에서는 실행해 보지 않았습니다.
