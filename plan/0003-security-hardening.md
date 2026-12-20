# 0003 보안 점검과 보강 — 플랜

- 명세: `spec/0003-security-hardening.md`

## 점검 결과 (2026-10-10)
| 영역 | 확인한 것 | 결과 |
|---|---|---|
| 공개 테이블 | anon으로 `tips`, `tip_contacts`, 비공개 `evidence`를 읽는다 | 0행. RLS 검사(`tests/sql`)가 매 PR에서 확인한다 |
| 함수 권한 | anon이 `finish_tip_review`를 실행한다 | 권한 없음(0004에서 회수) |
| 재빌드 API | `api/rebuild.js` 코드 | 토큰이 없으면 401, `is_admin()`이 거짓이면 403. Deploy Hook 주소는 서버 환경변수에만 있다 |
| 비밀 키 | 저장소와 빌드 결과물 | `.env.example`만 있다. `check:dist`가 매 빌드 검사한다 |
| 공개 데이터 | 전화번호, 이메일, 제보자 이름 | 없음 |
| 스토리지 | anon이 객체 목록을 조회한다 | 가능. 지금은 모든 객체가 공개 기록에 쓰여서 새로 드러나는 것은 없다. 이후 업로드부터 위험하다 → 정책 삭제 |
| 비율 제한 | `x-forwarded-for` 첫 값 | 요청자가 헤더를 보내면 첫 값이 바뀐다 → `cf-connecting-ip` 우선 |
| 보안 헤더 | 응답 헤더 | 없음 → 추가 |
| 의존성 | `npm audit --omit=dev` | 아래 표 |

| 패키지 | 권고 | 이 사이트에서 | 조치 |
|---|---|---|---|
| react-router 6.30.4 | SSR 하이드레이션 `deserializeErrors`(GHSA-337j-9hxr-rhxg) | 데이터 라우터를 쓰지 않는다(`BrowserRouter`, `StaticRouter`). 해당 코드 경로가 없다 | 6.30.6으로 올린다. 7.x 전환은 따로 |
| react-router | `<Link>` 역슬래시 오픈 리다이렉트(GHSA-wrjc-x8rr-h8h6) | 링크 대상이 모두 내부 경로다. 사용자 입력으로 이동하지 않는다 | 7.x 전환 때 함께 |
| maplibre-gl 4.7.1 | `DOM.sanitize` 우회 XSS(GHSA-jrc7-96c5-q579) | `Popup.setHTML`을 쓰지 않고, 지도 스타일을 코드에서 만든다. 외부 HTML이 들어가지 않는다 | maplibre 6, react-map-gl 8 전환은 따로 |

## 바뀌는 파일
- `vercel.json`: 보안 헤더.
- `scripts/migrations/0005_security_hardening.sql`(새 파일), `scripts/supabase_schema.sql`: `submit_tip`, `touch_updated_at`, 스토리지 정책.
- `tests/sql/security_test.sql`(새 파일), `tests/sql/run.sh`.
- `scripts/reach/check-live.mjs`: 헤더 확인.
- `package-lock.json`: react-router 6.30.6.

## 작업 순서
1. 마이그레이션 0005와 SQL 검사.
2. `vercel.json` 헤더와 `check-live` 확인.
3. 머지 뒤 운영자가 0005를 실행하고 Auth 설정 두 가지를 바꾼다.

## 위험
| 위험 | 대응 |
|---|---|
| 정책 삭제 뒤 공개 사진이 안 열린다 | 공개 버킷 주소는 RLS를 거치지 않는다. 적용 뒤 상세 페이지 사진을 연다 |
| `cf-connecting-ip`가 PostgREST까지 오지 않는다 | `x-forwarded-for` 첫 값으로 돌아간다. 지금보다 나빠지지 않는다 |
| `X-Frame-Options: DENY`가 Search Console 미리보기를 막는다 | 미리보기는 렌더링 서버가 직접 받는다. 프레임에 넣지 않는다 |

## 적용 결과 (2026-10-10)
| 항목 | 결과 |
|---|---|
| 보안 헤더 | 운영 회수 점검 통과(실행 38035558195) |
| 0005 | 운영자가 실행. 스토리지 정책은 `media_admin_write`만 남음, `touch_updated_at` search_path 고정, `submit_tip`이 `cf-connecting-ip` 사용 |
| 공개 미디어 | 0005 뒤 운영 점검(실행 38036822443)의 저장소 요청 200 62건, 206 1건, 304 1건. 4xx 없음 |
| Supabase 보안 경고 | `touch_updated_at` 경고 해소. 남은 경고(anon의 `is_admin`·`submit_tip` 실행, `admins` 정책 없음)는 의도한 설정 |
| 유출 비밀번호 차단 | Free 플랜이라 켤 수 없다. 운영자가 비밀번호 기준을 올렸다 |
| 신규 가입 | 꺼져 있음(운영자 확인) |

## 2026-10-25 CVE-2026-111497(Brotli 디코더, Node2Shell/HTTP2Shell)
| 경로 | 판단 |
|---|---|
| npm 의존성 | `brotli` 계열 패키지 없음(`npm ls`). Node 내장 zlib만 해당 |
| GitHub Actions | `setup-node`가 러너의 옛 22.x를 쓸 수 있었다. 모든 워크플로에 `check-latest: true`, CI에 22.23.4 미만이면 실패하는 확인 단계 |
| Vercel 함수(`api/`) | Vercel이 관리하는 Node 런타임. 운영자가 Node 버전 설정을 확인하고 재배포한다. 함수는 신뢰하는 곳(Supabase, Resend, Deploy Hook)에만 요청한다 |
| 정적 페이지 | Vercel CDN이 서빙한다. Node가 압축을 풀지 않는다 |
| Python 스크립트 | `urllib`만 쓴다. Brotli를 풀지 않는다 |

### npm audit (2026-10-25)
- 운영 번들: 4건, 지난 점검과 같다(maplibre-gl XSS 정제기, react-router). 쓰지 않는 기능이라 닿지 않는다.
- 개발 도구: 11건(vitest, vite 개발 서버, esbuild 개발 서버, postcss, browserslist, nanoid 등). 배포물에는 들어가지 않는다.
- `npm audit fix`(메이저 변경 없음)로 5건을 줄일 수 있지만 올라가는 판 일부가 배포된 지 0~6일이다(baseline-browser-mapping 2.11.33은 당일). 공급망 웜이 새 판으로 퍼진 전례가 있어 7일 뒤(2026-11-01 이후)에 적용한다.

## 2026-12-20 의존성 업그레이드(npm audit 0건)
운영자 지시: 보안 취약점을 찾으면 자동으로 패치한다.

| 패키지 | 전 | 후 | 이유 |
|---|---|---|---|
| `maplibre-gl` | 4.7.1 | 5.24.1(고정) | critical XSS 정제기 우회. 5.24.1부터 고쳐짐. 5.24.2는 배포 6일째라 쓰지 않는다 |
| `react-map-gl` | 7.1.9 | 8.1.3 | 7.x는 maplibre-gl 5를 받지 않는다. `react-map-gl/maplibre` 경로는 그대로다 |
| `react-router-dom` | 6.30.6 | 7.18.x | 역슬래시·탭 문자 열린 리디렉션, `matchPath` ReDoS. 7.18.3부터 고쳐짐 |
| `vite` | 5.4 | 6.4.6 | 개발 서버 원격 코드 실행 등. 6.4.6부터 고쳐짐 |
| `vitest` | 2.1 | 4.1.12 | UI 서버 파일 읽기, tinypool 프로토타입 오염 |
| `@vitejs/plugin-react` | 4.3 | 5.x | vite 6 지원 |

- 판단: 운영 번들의 두 항목은 이 사이트에서 닿지 않는다(지도 저작권 표기는 고정 문자열, 링크는 고정 경로). 그래도 쌓이지 않게 올린다.
- 공급망 대기: 잠금 파일을 `npm@11.21.1 install --before=2026-12-06`으로 다시 만들었다. 모든 판이 배포 14일 이상이다.
- npm 10.9.9는 vitest 4의 선택 피어를 풀다가 `Cannot read properties of null (reading 'edgesOut')`로 멈춘다. 잠금 파일만 npm 11로 만들고, CI의 `npm ci`(npm 10)는 그대로 통과한다.
- 코드 변경: `StaticRouter`를 `react-router-dom`에서 가져온다(7에서 `/server` 경로 삭제).
- e2e 대기 조건 수정: 라우터 7은 이동을 `startTransition`으로 반영한다. 언어 토글 검사의 `/\/about$/`는 `/en/about`에도 맞아서 이동 전에 `lang`을 읽었다. 경로를 정확히 기다리고 `lang` 갱신을 기다린 뒤 같은 값을 검사한다. 상세로 이동한 뒤 `title` 검사도 같은 이유로 CI에서 실패해서 `title` 갱신을 기다린다.
- 확인: `npm audit` 0건, 빌드, 단위 테스트 87개, `check:dist`, e2e, 장부 지도 보기(캔버스, 마커, 마커 클릭 이동).
