# 리드마그넷 CRM 운영 시스템

> 글로우업리즈 개발자 채용 과제 제출물입니다. 이 위키는 제출물을 처음 보는 분이 **무엇을 만들었고, 왜 그렇게 만들었고, 어떻게 확인할 수 있는지**를 빠르게 파악하도록 정리했습니다.

## 한 문단 요약

크리에이터가 인스타그램·X·유튜브·스레드에 올린 콘텐츠로 사람을 모으면, 그 사람들이 **어느 채널, 어느 크리에이터를 통해 신청했는지**를 증명하는 도구입니다. 운영자는 AI로 만든 신청 폼 HTML 파일 하나를 올려 캠페인을 열고, 채널·크리에이터별 배포 링크를 나눠 줍니다. 들어온 신청자는 암호화된 CRM 명단에 쌓이고, 운영자는 방문·신청·전환율을 채널과 크리에이터 단위로 봅니다. 성과형(R/S) 협업이 많은 회사에서 **정산 근거가 되는 매출 인프라**로 해석했습니다.

## 숫자로 보면

| | |
|---|---|
| 릴리스 | v0.1.0 필수 요구사항 → v0.5.1 (8회) |
| 병합한 PR | 54개 (이슈 하나 = 브랜치 하나 = PR 하나) |
| 백엔드 테스트 | 825개, 실제 PostgreSQL(Testcontainers) |
| 관리자 화면 테스트 | 183개 (한국어·영어 전환, 라이트·다크 테마) |
| 브라우저 E2E | 24단계 모두 통과, PR마다 GitHub Actions에서 자동 실행 |
| 결정 기록(ADR) | 23건 |

## 어디부터 보면 되나요

| 시간 | 순서 |
|---|---|
| **5분** | 이 페이지 → [화면으로 보는 기능](화면으로-보는-기능) |
| **15분** | 위 + [과제 해석](과제-해석) → [설계 하이라이트](설계-하이라이트) |
| **30분** | 위 + [품질과 테스트](품질과-테스트) → [개발 방식](개발-방식) → [결정 기록 요약](결정-기록-요약) |
| **직접 써 보기** | [직접 실행해 보기](직접-실행해-보기): Docker만 있으면 명령 한 줄 |

## 바로 실행

```bash
git clone https://github.com/kimcno3/lead-magnet-crm.git
cd lead-magnet-crm
scripts/local-up.sh
```

준비되면 http://localhost:5173 에서 `admin@example.com` / `change-me-local-only`(생성된 `.env`의 `ADMIN_SEED_PASSWORD`)로 로그인합니다. **글로우업리즈 사업(아카데미·MCN·요고 커머스·F&B)에 맞춘 예시 캠페인과 신청 95건**이 들어 있어 바로 둘러볼 수 있습니다(크리에이터·신청자는 가상 인물). 자세한 순서는 [직접 실행해 보기](직접-실행해-보기)에 있습니다.

## 기술 스택

Java 21 · Spring Boot 3.5 · Spring Security(OAuth2 Resource Server) · PostgreSQL 17 · Flyway · React 19 + Vite + TypeScript · Docker Compose · JUnit 5 + Testcontainers · Playwright · GitHub Actions

## 함께 보면 좋은 것

- 저장소: https://github.com/kimcno3/lead-magnet-crm
- 릴리스와 릴리스 노트: https://github.com/kimcno3/lead-magnet-crm/releases
- API 명세(OpenAPI): [docs/api/openapi.yaml](https://github.com/kimcno3/lead-magnet-crm/blob/main/docs/api/openapi.yaml), 로컬 실행 시 http://localhost:8080/swagger-ui.html
- 원본 문서(이 위키의 근거): [docs/](https://github.com/kimcno3/lead-magnet-crm/tree/main/docs)
