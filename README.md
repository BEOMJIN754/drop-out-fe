<div align="center">

<img src="docs/images/banner.png" alt="DROP" width="100%" />

# DROP. — Frontend

**Stay ahead of the release.**

관심 브랜드의 Drop · Collaboration · Collection 발매 일정을 한곳에서 보는 웹 서비스

[![Vue](https://img.shields.io/badge/Vue-3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)](#)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](#)
[![Playwright](https://img.shields.io/badge/Playwright-E2E-2EAD33?style=flat-square&logo=playwright&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#)

[Backend 저장소 →](https://github.com/BEOMJIN754/drop-out-be)

</div>

---

## 목차

- [기획 배경](#-기획-배경)
- [화면](#-화면)
- [UI 흐름](#-ui-흐름)
- [주요 기능](#-주요-기능)
- [백엔드 연동](#-백엔드-연동)
- [실행 방법](#-실행-방법)
- [E2E 테스트](#-e2e-테스트)
- [프로젝트 구조](#-프로젝트-구조)

## 💡 기획 배경

패션 브랜드의 발매 정보는 공식 홈페이지, SNS, 뉴스 페이지 등 브랜드마다 다른 곳에 올라옵니다. 여러 브랜드를 좋아하는 사람은 같은 사이트를 반복해서 확인해야 하고, 작은 브랜드나 SPA 브랜드의 협업 소식은 놓치기 쉽습니다.

**DROP**은 관심 브랜드만 팔로우해 두면 그 브랜드의 발매 예정 일정을 **My Drop** 한 화면에서 보여주고, 아직 없는 브랜드는 **요청**할 수 있게 합니다.

## 🖼 화면

<table>
  <tr>
    <td width="50%"><img src="docs/images/home.png" alt="홈" /></td>
    <td width="50%"><img src="docs/images/home-upcoming.png" alt="홈 - 발매 예정" /></td>
  </tr>
  <tr>
    <td align="center"><b>Home</b><br/>발매가 가장 가까운 릴리즈를 상단에</td>
    <td align="center"><b>Upcoming / Recent</b><br/>발매 예정 → 최근 발매 → 시즌·미정 순</td>
  </tr>
  <tr>
    <td><img src="docs/images/discover.png" alt="Discover" /></td>
    <td><img src="docs/images/brands.png" alt="Brands" /></td>
  </tr>
  <tr>
    <td align="center"><b>Discover</b><br/>상태 · 브랜드 · 릴리즈 유형 필터</td>
    <td align="center"><b>The Brands</b><br/>브랜드 디렉터리, 팔로우 / 언팔로우</td>
  </tr>
  <tr>
    <td><img src="docs/images/my-drop.png" alt="My Drop" /></td>
    <td><img src="docs/images/request.png" alt="Request" /></td>
  </tr>
  <tr>
    <td align="center"><b>My Drop</b><br/>팔로우한 브랜드의 발매 예정만</td>
    <td align="center"><b>Your Next Brand</b><br/>브랜드 등록 요청 · 내 요청 상태</td>
  </tr>
</table>

## 🧭 UI 흐름

<img src="docs/images/ui-flow.png" alt="UI 흐름" width="100%" />

| 사용자 | 흐름 |
| --- | --- |
| 비회원 | 홈 → 브랜드 → Discover (브랜드별 릴리즈) |
| 회원 | 로그인 → 홈 → Brands(팔로우) · **My Drop** · Request |
| 관리자 | 로그인 → 홈 → 브랜드 요청 목록 (승인 · 거절) |

## ✨ 주요 기능

- **Home** — 가장 가까운 발매를 히어로로, 아래로 발매 예정 / 최근 발매 / 시즌·일정 미정 순 정렬
- **Discover** — 발매 상태(`UPCOMING`·`RELEASED`·`UNKNOWN`), 브랜드, 릴리즈 유형 필터
- **Search** — 브랜드, 컬렉션 제목, 릴리즈 유형으로 검색
- **Brands** — 브랜드 디렉터리와 팔로우/언팔로우. 비로그인 상태에서 팔로우를 누르면 로그인 후 이어서 처리
- **My Drop** — 로그인 사용자 전용. 팔로우가 없으면 온보딩, 있으면 해당 브랜드의 발매 예정을 그리드/리스트로
- **릴리즈 상세** — 설명, 발매일과 일정 출처(`dateLabel`), 공식 공지 링크, 날짜가 확정된 경우 **`.ics` 캘린더 파일 다운로드**
- **Brand Request** — 브랜드명·공식 URL·요청 사유 제출, 내 요청의 처리 상태 확인
- **Admin Requests** — 관리자 전용 요청 목록과 승인/거절
- **접근성 · 반응형** — 키보드로 쓸 수 있는 모달(포커스 관리, `Esc` 닫기), 모바일 내비게이션과 가로 스크롤 없는 그리드

## 🔗 백엔드 연동

브랜드·릴리즈는 [drop-out-be](https://github.com/BEOMJIN754/drop-out-be) API에서 가져옵니다. API가 응답하지 않으면 데모 데이터로 대신하지 않고 안내 메시지를 보여줍니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant FE as DROP (Vue)
    participant BE as Spring Boot API

    FE->>BE: GET /api/auth/me
    BE-->>FE: 세션 사용자 · role
    FE->>BE: GET /api/brands
    FE->>BE: GET /api/releases?brand={id}
    U->>FE: 브랜드 팔로우
    FE->>BE: GET /api/auth/csrf
    FE->>BE: PUT /api/me/follows/{brandId} (CSRF 헤더)
    FE->>BE: GET /api/me/follows
    BE-->>FE: 팔로우 브랜드 ID 목록 → My Drop 필터
```

- **인증**: 서버 세션 쿠키. 로그인 외의 쓰기 요청은 `/api/auth/csrf` 로 받은 토큰을 헤더에 붙여 보냅니다.
- **응답 검증**: ID가 안전한 정수인지, 릴리즈가 요청한 브랜드에 속하는지 확인한 뒤에만 화면에 반영합니다.
- **Enum**: API 값과 화면 라벨을 [`src/enums.js`](src/enums.js) 한 곳에서 관리하고, 요청에는 항상 Enum 값을 보냅니다.
- **라우팅**: 해시 라우팅 (`#home`, `#discover`, `#brands`, `#my-drop`, `#brand-request`, `#admin-requests`). My Drop은 로그인, 요청 관리는 관리자일 때만 열립니다.

## 🚀 실행 방법

```bash
npm install
npm run dev        # Vite 개발 서버, /api → http://localhost:8080 프록시
```

```bash
npm run build      # dist/ 에 프로덕션 빌드
npm run preview    # 빌드 결과 로컬 확인
```

> 백엔드([drop-out-be](https://github.com/BEOMJIN754/drop-out-be))를 `:8080` 에서 먼저 실행해야 브랜드·릴리즈가 보입니다.

## 🧪 E2E 테스트

```bash
npx playwright install chromium
npm run test:e2e
```

| 파일 | 확인하는 것 |
| --- | --- |
| `drop.spec.js` | 비로그인 홈과 이미지 로딩, 로그인, Discover 필터, 검색 → 상세 → `.ics` 다운로드, 로그아웃 상태 팔로우 → 로그인 후 이어서 처리, 모바일 가로 넘침 |
| `follows.spec.js` | 새로고침 후에도 팔로우 유지, 계정이 바뀌면 초기화 |
| `brand-requests.spec.js` | 관리자 승인·거절과 상태 반영, 모바일 요청 제출, 일반 사용자의 관리자 페이지 차단 |
| `numeric-ids.spec.js` | DB 숫자 ID로 브랜드 필터와 릴리즈 상세 동작 |

## 📁 프로젝트 구조

```
src/
├── App.vue                 # 페이지 상태 · 해시 라우팅 · 인증 · 팔로우 · 모달
├── data.js                 # 브랜드 · 릴리즈 API 로딩과 응답 검증, 날짜 포맷 (Asia/Seoul)
├── enums.js                # API Enum 값과 화면 라벨
├── style.css               # 모노크롬 에디토리얼 스타일
└── components/
    ├── Header.vue · Footer.vue
    ├── HeroRelease.vue     # 홈 상단 히어로
    ├── ReleaseGrid.vue · ReleaseCard.vue · SectionHeader.vue
    ├── BrandList.vue       # 브랜드 디렉터리 · 팔로우
    ├── MyDropSection.vue · MyDropList.vue · EmptyMyDrop.vue
    ├── BrandRequests.vue   # 요청 제출 · 내 요청 · 관리자 검토
    └── ModalShell.vue      # 포커스 관리 · Esc 닫기
tests/                      # Playwright E2E
```

> 홈 에디토리얼 이미지는 Unsplash 사진을 로컬에 둔 것으로, 실제 브랜드 상품이 아닙니다. 폰트는 Google Fonts를 쓰고 시스템 폰트로 대체됩니다.

---

<div align="center">

**이범진** · 1인 프로젝트 (기획 · 백엔드 · 프론트엔드 · 크롤러)

</div>
