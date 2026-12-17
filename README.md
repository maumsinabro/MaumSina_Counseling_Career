# PC-ARC 채용현황 조회 API v2
기존 Supabase Edge Function `pcarc-recruitment-summary` 대체 버전입니다. HTML index_v3.html과 응답 버전을 맞춰 배포하십시오.
 
## 적용 순서
1. 이미 운영 중이라면 기존 Function 소스를 백업합니다.
2. Nhost PostgreSQL의 `public.work24_recruitment`에 SELECT만 허용된 계정의 접속 주소를 Supabase Secrets `PCARC_NHOST_READONLY_DATABASE_URL`에 설정합니다. DB 주소/비밀번호는 HTML이나 GitHub에 넣지 않습니다. SSL 검증이 가능한 접속이 필요합니다.
3. `PCARC_WEB_ORIGIN`에는 실제 PC-ARC GitHub Pages 출처(예: https://maumsinabro.github.io, 경로 제외)를 설정합니다.
4. 기존 직원 인증이 적용된 동일 Supabase 프로젝트에 이 폴더의 Function을 배포합니다. `SUPABASE_ANON_KEY`가 없으면 `PCARC_SUPABASE_PUBLISHABLE_KEY`를 설정합니다. 기존 내부 인증/활성 직원 검증은 유지했습니다.
5. index_v3.html을 index.html로 변경하여 PC-ARC GitHub Pages에 배포합니다.
6. 활성 직원 로그인 후 전국 및 창원시 숫자, 부산·경남 TOP5, 최근 갱신을 Nhost SQL 결과와 대조합니다. 비활성/미로그인 요청은 인증 오류가 반환되어야 합니다.

## 항목 정의
- 전국 = DB에 저장된 전체 공고(마감 경과 공고가 보유 중이면 포함). 지역 = 선택한 부산 또는 경남 시·군. 창원시 구 단위는 창원시로 합산. 경남 시·군 정보가 불명확한 공고는 경남 전체에만 포함.
- 신규 = 한국시간 오늘 등록 공고, 마감 = 오늘부터 7개 달력 날짜.
- 전월 대비 = 당월 1일~오늘 등록 건수와 전월 1일~같은 일자까지의 등록 건수 비교. 현재 보유 DB 기준이고 전월 0이면 계산하지 않음.
- 직종별 = 원본 occupation_code 상위 4개 + 나머지 기타. 공식 코드명 테이블 확인 전에는 원본 코드로 표시. 고용형태도 원본 코드 표시.
- 최근 갱신 = 전체 last_seen_at 최댓값(KST). 수집 건수 = DB 보유 공고 수. 수집 상태의 '데이터 확인'은 조회 성공 및 갱신일 확인을 의미하고 수집기 성공 로그를 의미하지 않음.
- 1일 3회는 기존 운영 계획이며 Nhost에 실행 주기/수집 로그 테이블이 확인되지 않아 계획으로 명시했습니다.
- 연동 실패 시 실제값 대신 가상 데이터로 대체하지 않고 조회 실패 및 — 표시. 직업정보/역량강화 프로그램은 기존 예시 기능 유지, Nhost 연동 대상 아님.
- API는 Nhost 데이터 읽기 전용입니다. 기존 DB 스키마 변경 없음.

## 검증 한계
가상 응답 기반 JS 로직과 구문 검사 완료. 실제 Nhost 연결, SQL 실행, Supabase 배포 및 브라우저 픽셀 렌더링은 미검증입니다.
