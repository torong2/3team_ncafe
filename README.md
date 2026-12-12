<div align="center">

# ☕📻 삼다방

**차와 음악이 있는 레트로 다방, 삼다방 (SINCE 1987)**

메뉴를 주문하고, 듣고 싶은 노래와 사연을 신청하면 매장 안 모든 화면에서 같은 곡이 흘러나오는 카페 주문, 뮤직박스 서비스

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](frontend/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](frontend/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)](frontend/)
<br/>
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-6DB33F?logo=springboot&logoColor=white)](backend/)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](backend/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](backend/)

[원본 팀 저장소](https://github.com/likelion-backendschool-9th/3team_ncafe)

</div>

<div align="center">

<img src="docs/readme/home.gif" width="720" alt="home" />

</div>

> 화면은 로컬에서 데모 메뉴와 데모 계정으로 촬영했습니다.

> 이 저장소는 팀 저장소 [likelion-backendschool-9th/3team_ncafe](https://github.com/likelion-backendschool-9th/3team_ncafe)의 복제본입니다. 이슈, PR, 코드 리뷰 기록은 원본 저장소에서 볼 수 있습니다.

## 목차

- [프로젝트 소개](#프로젝트-소개)
    - [콘셉트](#콘셉트)
- [핵심 이용 흐름](#핵심-이용-흐름)
- [주요 기능](#주요-기능)
    - [손님](#손님)
    - [관리자](#관리자)
- [뮤직박스](#뮤직박스)
- [시스템 설계](#시스템-설계)
- [협업 방식](#협업-방식)
- [기술 스택](#기술-스택)
- [실행 방법](#실행-방법)
- [문서](#문서)
- [만든 사람들](#만든-사람들)

## 프로젝트 소개

<div align="center">

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2026-10-07 ~ 2026-10-28 |
| 팀 규모 | 7명 |
| 목표 | 1970~80년대 다방 감성을 담은 카페 주문과 신청곡 서비스 만들기 |
| 핵심 기능 | 메뉴 주문, 뮤직박스(신청곡, 사연) |
| 연결 기능 | 장바구니, 주문 내역, 내 신청곡, 관리자 운영 화면 |

</div>

1970~80년대 다방을 콘셉트로 한 카페 서비스입니다. 손님은 메뉴를 골라 주문하고, 듣고 싶은 노래와 사연을 신청곡 메모지에 남깁니다. 관리자는 메뉴와 주문을 관리하고, 접수된 신청곡에 YouTube 영상을 붙여 DJ처럼 순서대로 틀어 줍니다.

### 콘셉트

옛 다방의 원목 테이블, 벨벳 소파, 전등 불빛, LP 턴테이블을 화면에 옮겼습니다. 레트로 느낌은 색, 글꼴, 질감 같은 작은 요소로 내고, 화면 배치는 현대적으로 깔끔하게 유지합니다.

| 역할 | 이름 | 쓰임 |
| --- | --- | --- |
| 바탕 | 연유 크림 `#F4E9D4` | 페이지, 카드 배경. 바랜 다방 벽지와 메뉴판 종이 느낌 |
| 메인 | 월넛 고동 `#3B2418` | 본문 글자, 헤더, 푸터, 테두리. 원목 테이블과 쌍화차 색 |
| 포인트 | 팥 버건디 `#8C2F2B` | 버튼, 활성 탭, 강조. 벨벳 소파와 빨간 성냥갑 색 |

- 모든 글자 색 조합은 WCAG AA 이상의 대비를 지킵니다 (고동 글자 / 크림 배경 12.02:1).
- 상태는 색만으로 구분하지 않고 밑줄, 아이콘, 글자를 함께 씁니다.

## 핵심 이용 흐름

```
  메뉴 고르기  →  장바구니  →  주문  →  주문 확인  →  신청곡 보내기
```

1. **메뉴 고르기:** 홈이나 메뉴 화면에서 카테고리와 검색으로 메뉴를 찾습니다.
2. **장바구니:** 메뉴 상세에서 온도(HOT/ICED)와 수량을 골라 장바구니에 담습니다.
3. **주문:** 매장, 포장, 카운터 결제 수단(카드, 현금), 요청사항을 적어 주문합니다.
4. **주문 확인:** 주문 내역에서 주문 상태와 관리자 취소 사유를 확인합니다.
5. **신청곡 보내기:** 뮤직박스에 사연과 신청곡을 남기면, 관리자가 영상을 붙여 매장에 틀어 줍니다.

## 주요 기능

### 손님

<div align="center">

<img src="docs/readme/menu.gif" width="720" alt="menu" />

</div>

| 화면 | 기능 |
| --- | --- |
| 홈 `/` | 추천 메뉴, 지금 흐르는 신청곡(DJ 부스)과 다음 차례 사연 3장, 현재 사연 음성으로 듣기 |
| 메뉴 `/menus`, `/menus/[slug]` | 카테고리, 검색어, 판매 상태, 정렬로 찾기, 온도와 수량을 골라 장바구니 담기 |
| 장바구니 `/cart` | 회원별 서버 장바구니, 수량 변경, 삭제, 주문할 항목 선택 |
| 주문 `/checkout` | 매장/포장, 결제 수단, 요청사항 입력 후 주문 |
| 주문 내역 `/my/orders` | 진행 중, 지난 주문, 상태와 취소 사유 확인 |
| 뮤직박스 `/musicbox` | 지금 나오는 곡 함께 듣기(볼륨 조절), 신청곡 목록, 신청곡, 사연 보내기 |
| 내 신청곡 `/my/songs` | 내가 보낸 신청곡의 진행 상태 확인, 재생 중이 아닌 곡 삭제 |

### 관리자

<div align="center">

<img src="docs/readme/admin_songs.gif" width="720" alt="admin_songs" />

</div>

| 화면 | 기능 |
| --- | --- |
| 관리자 홈 `/admin` | 메뉴 현황, 처리 중 주문 수, 대기 신청곡 수 |
| 회원 `/admin/users` | 회원 검색, 조회, 고객 정지, 해제 |
| 카테고리 `/admin/categories` | 추가, 수정, 삭제, 순서 변경 (삭제하면 메뉴는 `기타`로 이동) |
| 메뉴 `/admin/menus` | 등록, 수정, 숨김, 신메뉴, 추천 표시 |
| 주문 `/admin/orders` | 접수 → 준비 중 → 준비 완료 → 완료 단계 변경과 되돌리기, 접수 단계에서 사유를 적고 취소 |
| 신청곡 `/admin/songs` | 접수된 사연에 YouTube 링크를 붙여 플레이리스트에 담기, 순서 변경, 지금 재생, 재생 완료, 선곡 취소 |

## 뮤직박스

<div align="center">

<img src="docs/readme/musicbox.gif" width="720" alt="musicbox" />

</div>

```mermaid
stateDiagram-v2
    [*] --> pending: 손님 신청
    pending --> queued: 관리자가 YouTube 영상을 붙여 플레이리스트에 담음
    pending --> cancelled: 관리자 신청 취소
    queued --> playing: 재생 중인 곡이 없거나 앞 곡이 끝남 / 지금 재생
    playing --> played: 영상 길이만큼 지남 / 관리자 재생 완료
    playing --> pending: 관리자 선곡 취소
    queued --> pending: 접수함으로 되돌리기
    played --> pending: 접수함으로 되돌리기
```

| 원칙 | 동작 |
| --- | --- |
| 곡 넘기기는 서버 시각이 정함 | 재생 중인 곡의 `시작 시각 + 영상 길이`가 지나면, 다음 요청이 들어올 때 서버가 다음 곡으로 넘깁니다. 별도 스케줄러 없이, 그사이 여러 곡이 지났으면 한 번에 따라잡습니다. |
| 모든 화면이 같은 지점을 들음 | 서버가 내려준 `serverNow`와 `startedAt`으로 재생 위치를 계산해, 손님 기기 시계가 틀려도 같은 위치에서 재생됩니다. |
| 바뀐 것만 다시 받음 | 곡 상태가 바뀔 때마다 `revision`이 오르고, 열린 화면은 3초마다 이 숫자만 비교해 달라졌을 때만 화면을 새로 받습니다. |
| 동시 조작을 한 줄로 세움 | 곡을 바꾸는 작업은 `music_box_state` 한 행을 `SELECT ... FOR UPDATE`로 잠근 뒤 처리해, 재생 중인 곡이 둘이 되지 않습니다. |
| 사연 읽어 주기 | 현재 곡의 사연을 Typecast TTS로 읽어 줍니다. |

## 시스템 설계

### 전체 구조

```mermaid
flowchart LR
    B[브라우저] -- 페이지 요청 / Server Action --> N[Next.js 서버]
    N -- REST /api/v1 + 세션 쿠키, CSRF --> S[Spring Boot]
    B -- 3초 폴링 GET /api/v1/musicbox/songs/now --> N
    S -- JPA --> P[(PostgreSQL)]
    N -- 사연 TTS --> T[Typecast API]
    B -- 영상 재생 --> Y[YouTube]
```

| 구성 요소 | 역할 |
| --- | --- |
| Next.js | 화면 조회는 서버 컴포넌트가, 변경은 Server Action이 백엔드 API를 호출합니다. 브라우저는 백엔드 주소를 직접 알지 못합니다. |
| Spring Boot | 회원, 메뉴, 장바구니, 주문, 뮤직박스 REST API를 제공합니다. API는 공개, 고객(`my`), 관리자(`admin`)로 나눕니다. |
| PostgreSQL | 회원, 메뉴, 주문, 신청곡 데이터를 저장합니다. |

### 주요 설계 결정

| 주제 | 결정 |
| --- | --- |
| 인증 | Spring Security 세션(JSESSIONID)과 CSRF 토큰을 씁니다. 공개 회원가입은 고객 계정만 만듭니다. |
| 주문 중복 방지 | 주문마다 `idempotency_key`와 요청 지문을 저장해, 같은 주문이 두 번 들어와도 한 번만 만들어집니다. |
| 주문 상태 변경 | `status_version`으로 낙관적 잠금을 걸어, 관리자 두 명이 동시에 상태를 바꿔도 덮어쓰지 않습니다. |
| 주문 내역 보존 | 주문 당시 메뉴 이름, 이미지, 가격을 주문 항목에 복사해, 메뉴가 바뀌거나 숨겨져도 주문 내역은 그대로 보입니다. |
| 뮤직박스 동시성 | 단일 행 `music_box_state`를 잠금 대상이자 화면 갱신 신호(`revision`)로 씁니다. |
| 카테고리 삭제 | 삭제된 카테고리의 메뉴는 항상 마지막 순서인 `기타` 카테고리로 옮깁니다. |

### ERD

테이블: `users`, `categories`, `menus`, `cart_items`, `orders`, `order_items`, `songs`, `music_box_state`

```mermaid
erDiagram
    User ||--o{ CartItem : "담는다"
    User ||--o{ Order : "주문한다"
    User ||--o{ Song : "신청한다"
    Category ||--o{ Menu : "포함한다"
    Menu ||--o{ CartItem : "담긴다"
    Menu ||--o{ OrderItem : "주문된다"
    Order ||--|{ OrderItem : "구성된다"

    User {
      bigint id PK
      varchar email UK
      varchar password_hash
      varchar name
      varchar role "customer | admin"
      varchar status "active | suspended"
    }
    Category {
      bigint id PK
      varchar name UK
      int display_order UK
      boolean is_fallback "기타 카테고리"
    }
    Menu {
      bigint id PK
      bigint category_id FK
      varchar slug UK
      varchar name
      int price
      boolean available
      boolean is_new
      boolean recommended
      boolean supports_hot
      boolean supports_iced
      timestamptz archived_at "숨김 시각"
    }
    CartItem {
      bigint id PK
      bigint user_id "회원 id"
      bigint menu_id FK
      varchar temperature "hot | iced | null"
      int quantity
    }
    Order {
      bigint id PK
      bigint customer_id "회원 id"
      varchar order_type "dine-in | takeout"
      varchar payment_method "card | cash"
      varchar status "received ~ completed | canceled"
      varchar cancel_reason
      int total_amount
      int status_version "낙관적 잠금"
      varchar idempotency_key
    }
    OrderItem {
      bigint id PK
      bigint order_id FK
      bigint menu_id FK
      varchar menu_name "주문 당시 스냅샷"
      int unit_price
      int quantity
      int line_total
    }
    Song {
      bigint id PK
      bigint user_id FK
      varchar song_title
      varchar artist
      text story
      varchar status "pending | queued | playing | played | cancelled"
      varchar youtube_video_id
      int playlist_order
      int duration_seconds
      timestamptz started_at
    }
    MusicBoxState {
      bigint id PK "항상 1"
      bigint revision
    }
```

전체 컬럼과 개념 ERD(Chen 표기법)는 [DB 설계 문서](docs/database-design.md)에 있습니다.

## 협업 방식

| 항목 | 내용 |
| --- | --- |
| 브랜치 | `develop`에서 기능 브랜치를 만들고 PR로 병합합니다 ([AGENTS.md](AGENTS.md)). |
| PR | 목적, 변경 내용, 테스트 방법을 적고, 화면 변경은 대응하는 백엔드 컨트롤러, 엔드포인트를 함께 적습니다. |
| 설계 문서 | 라우트-컨트롤러 매핑표([docs/FRONTEND.md](docs/FRONTEND.md))와 API 계약 문서를 기준으로 프론트와 백엔드를 맞춥니다. |
| AI 활용 | 저장소에 AI 에이전트용 규칙 문서(`AGENTS.md`, `CLAUDE.md`)를 두고, 기능마다 계획 문서를 남긴 뒤 구현합니다. |
| 규모 | 병합 PR 114건 |

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| 프론트엔드 | Next.js 16 (App Router, Server Actions), React 19, TypeScript 6 |
| 백엔드 | Java 21, Spring Boot 4 (Web MVC, Data JPA, Validation, Security) |
| 데이터베이스 | PostgreSQL |
| 인증 | Spring Security 세션 + CSRF 토큰 |
| 외부 연동 | YouTube IFrame Player API, Typecast TTS |
| 테스트 | JUnit 5, Testcontainers(PostgreSQL), Playwright, axe-core |

## 실행 방법

### 백엔드

`backend/.env`에 PostgreSQL 접속 정보를 적습니다. 테이블은 시작할 때 엔티티 기준으로 만들어집니다(`ddl-auto=update`).

```properties
DB_URL=jdbc:postgresql://localhost:5432/ncafe
DB_USERNAME=...
DB_PASSWORD=...
```

```bash
cd backend
./gradlew bootRun
# 데모 메뉴를 함께 넣으려면
./gradlew bootRun --args='--spring.profiles.active=seed'
```

### 프론트엔드

```bash
cd frontend
npm install
cp .env.local.example .env.local   # API_ORIGIN=http://localhost:8080
npm run dev                        # http://localhost:3000
```

- `TYPECAST_API_KEY`는 선택입니다. 없으면 사연 음성 듣기만 동작하지 않습니다.
- 관리자 계정은 가입한 계정의 역할을 DB에서 바꿉니다: `update users set role = 'admin' where email = '...';`

### 테스트

```bash
cd backend && ./gradlew test               # 단위, 슬라이스 테스트
cd backend && ./gradlew integrationTest    # PostgreSQL 컨테이너 통합 테스트 (Docker 필요)
cd frontend && npm run lint && npm run typecheck
```

Playwright E2E 절차는 [frontend/e2e/README.md](frontend/e2e/README.md)를 따릅니다.

## 문서

| 문서 | 내용 |
| --- | --- |
| [docs/FRONTEND.md](docs/FRONTEND.md) | 라우트-컨트롤러 매핑, 프론트 개발 규칙, PR 체크리스트 |
| [backend/docs/2026-10-20-backend-blueprint.md](backend/docs/2026-10-20-backend-blueprint.md) | API 계약 |
| [docs/database-design.md](docs/database-design.md) | DB 설계와 개념 ERD |
| [GLOSSARY.md](GLOSSARY.md) | 용어집 |
| [AGENTS.md](AGENTS.md) | Git 브랜치, 커밋, PR 규칙 |

## 만든 사람들

<div align="center">
<table>
  <tr>
    <td align="center">
      <a href="https://github.com/torong2">
        <img src="https://github.com/torong2.png" width="90" alt="차재인" /><br />
        <b>차재인</b>
      </a><br />
      장바구니, 신청곡 관리<br />선곡, 재생 API
    </td>
    <td align="center">
      <a href="https://github.com/isle-blu">
        <img src="https://github.com/isle-blu.png" width="90" alt="isle-blu" /><br />
        <b>isle-blu</b>
      </a><br />
      메뉴, 카테고리 관리<br />뮤직박스, DB 설계
    </td>
    <td align="center">
      <a href="https://github.com/JUNHORANG">
        <img src="https://github.com/JUNHORANG.png" width="90" alt="JUNHORANG" /><br />
        <b>JUNHORANG</b>
      </a><br />
      메뉴 상세, 마이페이지<br />관리자 홈, 회원 관리
    </td>
    <td align="center">
      <a href="https://github.com/ggwg1121">
        <img src="https://github.com/ggwg1121.png" width="90" alt="ggwg1121" /><br />
        <b>ggwg1121</b>
      </a><br />
      뮤직박스 화면, 주문 화면<br />장바구니, 메뉴 API
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/gihyeonBae">
        <img src="https://github.com/gihyeonBae.png" width="90" alt="gihyeonBae" /><br />
        <b>gihyeonBae</b>
      </a><br />
      회원가입, 세션 인증<br />보안 설정
    </td>
    <td align="center">
      <a href="https://github.com/D-Gyun103">
        <img src="https://github.com/D-Gyun103.png" width="90" alt="D-Gyun103" /><br />
        <b>D-Gyun103</b>
      </a><br />
      관리자 주문 관리<br />주문 취소 사유
    </td>
    <td align="center">
      <a href="https://github.com/OMS-cc">
        <img src="https://github.com/OMS-cc.png" width="90" alt="OMS-cc" /><br />
        <b>OMS-cc</b>
      </a><br />
      주문 생성<br />내 주문 조회
    </td>
  </tr>
</table>
</div>

### 내가 맡은 부분 (차재인)

| 영역 | 한 일 |
| --- | --- |
| 초기 화면 | 사용자 홈, 전체 메뉴, 메뉴 상세 화면, 관리자 카테고리 관리, 레트로 다방 디자인 첫 적용 (#4) |
| 장바구니 | 장바구니 조회, 수정 화면, HOT/ICE 온도별 담기, 수량 조절, 선택 삭제 (#16) |
| 선곡, 재생 API | 관리자 선곡, 재생 API 8개, `music_box_state`를 비관적 잠금(`PESSIMISTIC_WRITE`)으로 잠가 재생 중인 곡을 하나로 보장, 서비스, 컨트롤러 테스트 (#78) |
| 화면 연결 | 관리자 신청곡 화면을 mock에서 백엔드 API로 전환 (#85) |
| 라우트 정리 | WBS 기준으로 화면 경로 통일 (`/mypage` → `/my`, `/music-box` → `/musicbox` 등) (#50) |
