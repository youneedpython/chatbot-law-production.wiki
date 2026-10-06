# 배포와 CI CD

이 쪽은 저장소 Workflow에 정의된 CI와 AWS 배포 구성을 정리합니다. 실제 현재 배포 상태와 도메인은 별도 운영 확인이 필요합니다.

## 배포 흐름

```text
Pull Request → Backend Test / Frontend Build
main 또는 dev Push
    ├─ backend/**  → ZIP → S3 → Elastic Beanstalk
    └─ frontend/** → npm ci → Vite Build → S3 → CloudFront Invalidation
```

## Workflow

| 파일 | 조건 | 주요 작업 |
|---|---|---|
| `ci-pr-check.yml` | `main`, `dev` 대상 Pull Request | 변경 경로에 따라 Backend Test와 Frontend Build |
| `deploy-backend-eb.yml` | `main`, `dev`의 Backend 경로 Push | Backend ZIP을 Elastic Beanstalk에 배포 (`main`은 `prod`, `dev`는 `dev` Environment) |
| `deploy-frontend-dev.yml` | `dev`의 Frontend 경로 Push | `dist/`를 dev용 S3에 동기화하고 CloudFront Cache 무효화 |
| `deploy-frontend-prod.yml` | `main`의 Frontend 경로 Push | `dist/`를 S3에 동기화하고 CloudFront Cache 무효화 |

## 인증과 운영

GitHub Actions는 AWS OIDC로 IAM Role을 Assume합니다. 장기 Access Key를 Workflow에 저장하지 않습니다. Backend는 `backend/Procfile`의 Gunicorn과 Uvicorn Worker로 실행하며 `/health`를 Health Check 경로로 사용합니다.

## 확인되지 않은 항목

저장소 문서만으로 현재 AWS 환경이 살아 있는지, 실제 도메인과 마지막 배포가 언제인지 확인하지 않았습니다.
