# 리드마그넷 CRM 운영 시스템

운영자가 AI로 만든 단일 HTML 신청 폼을 올려 캠페인과 채널별(인스타그램·X·유튜브·스레드) 배포 링크를 만들고, 방문자의 신청을 CRM 명단으로 모아 채널·크리에이터별 성과를 보는 시스템입니다. 글로우업리즈 개발자 채용 과제 제출물입니다.

- 저장소: https://github.com/kimcno3/lead-magnet-crm
- 최신 릴리스: https://github.com/kimcno3/lead-magnet-crm/releases/latest
- 스택: Java 21 · Spring Boot 3.5 · PostgreSQL 17 · React 19 + Vite · Docker Compose · Playwright

## 읽는 순서

| 순서 | 문서 | 이런 걸 볼 수 있습니다 |
|---|---|---|
| 1 | [제출 개요](제출-개요) | 과제를 어떻게 해석했고 무엇을 만들었는지, 보안 설계, 테스트 전략, 버전별 기능 |
| 2 | [사용 가이드](사용-가이드) | 화면별 사용법과 유스케이스. 로컬에서 직접 써 볼 때 |
| 3 | [과제 해석과 계획](과제-해석과-계획) | 요구사항 해석, 데이터 모델, 지표 정의, API, 이슈 순서 |
| 4 | [ADR 목록](ADR-목록) | 주요 결정 22건과 그 이유 |
| 5 | [진행 현황](진행-현황) | 이슈·PR 단위 진행 기록과 남은 일 |

## 직접 실행하기

저장소를 받은 뒤 루트에서 한 줄이면 됩니다(Docker 필요). `.env`가 없으면 키를 새로 만들고, 준비되면 접속 주소를 알려 줍니다.

```bash
git clone https://github.com/kimcno3/lead-magnet-crm.git && cd lead-magnet-crm
scripts/local-up.sh
```

수동으로 하려면:

필요한 것: Docker (Compose v2)

가장 빠른 방법은 스크립트 하나입니다. `.env`가 없으면 키를 새로 만들고, 전체 시스템을 띄운 뒤 준비되면 접속 주소를 알려 줍니다(`--fresh`는 DB를 비우고 새로 띄움).

```bash
scripts/local-up.sh
```

수동으로 하려면:

```bash
# .env.example을 복사하면서 JWT_SECRET, 개인정보 암호화 키 두 개, 폼 토큰 키를 새로 만든다(자리표시 값으로는 기동하지 않는다)
sed -e "s|^JWT_SECRET=.*|JWT_SECRET=$(openssl rand -base64 48)|" \
    -e "s|^LEAD_ENC_KEY=.*|LEAD_ENC_KEY=$(openssl rand -base64 32)|" \
    -e "s|^LEAD_HMAC_KEY=.*|LEAD_HMAC_KEY=$(openssl rand -base64 32)|" \
    -e "s|^FORM_TOKEN_KEY=.*|FORM_TOKEN_KEY=$(openssl rand -base64 32)|" .env.example > .env
docker compose up --build
```

| 주소 | 내용 |
|---|---|
| http://localhost:5173 | 관리자 화면 (admin-web). 계정은 `.env`의 `ADMIN_SEED_EMAIL`, `ADMIN_SEED_PASSWORD` |
| http://localhost:8080/actuator/health | backend 헬스체크 (admin 출처) |
| http://localhost:8080/swagger-ui.html | API 문서 (admin 출처) |
| http://localhost:8081/f/{slug} | 공개 폼 출처 (/f/{slug}, /l/{code}). 폼은 관리자 화면에서 게시한 뒤 열린다 |

종료: `docker compose down` (DB 데이터까지 지우려면 `docker compose down -v`)

막히면 [문제 해결](문제-해결)을 보세요.
