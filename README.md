# 노경빈 | 웹 개발 포트폴리오

> **끝까지 원인을 추적해 안정적인 구조를 만드는 웹 개발자**

`#원인추적` `#데이터정합성` `#Git협업`

📧 yuzukirin@naver.com · 📱 010-9551-0800

## 프로필

- **교육:** 더조은컴퓨터아카데미 AI활용 풀스택 부트캠프 (2026.07 ~ 2027.02)
- **학력:** 대학교 일본학과 (2018.03 ~ 2024.02 수료)
- **자격증:** 정보처리기사 (취득 예정)
- **병역:** 군필 · 사회복무요원 (2021.02 ~ 2022.11)
- **학습:** React, Spring, REST API, MySQL, Flutter, Git/Jira
- **OA:** 한글, MS Word, PowerPoint, Excel

## 기술 스택

| 분야 | 기술 |
|---|---|
| Backend | Java, Spring Boot, Spring MVC, Node.js, Express, Python, Django |
| Frontend | Thymeleaf, EJS, JavaScript (Fetch API), HTML5, CSS3 |
| Database | MySQL, Spring Data JPA, SQLite, H2 |
| Tools | Git, GitHub, IntelliJ IDEA, Gradle, Lombok |

## 프로젝트

| 프로젝트 | 기간 / 인원 | 주요 기술 |
|---|---|---|
| [Safe pet](#1-safe-pet) | 2026.10.30 ~ 12.07 / 4인 | Spring Boot, JPA, Thymeleaf, MySQL |
| [동네픽](#2-동네픽) | 2026.11.23 ~ 12.05 / 4인 | Node.js, Express, EJS, JWT |
| [게임 경매장 시세 등록시스템](#3-게임-경매장-시세-등록시스템) | 1인 개발 | Python, Django, Chart.js |

---

## 1. Safe pet

**알레르기 걱정 없이 사료·간식을 구매할 수 있는 반려동물 쇼핑몰**

- **개발 배경:** 성분을 일일이 확인하지 않으면 알레르기 유발 상품을 놓칠 수 있습니다.
- **담당 (풀스택):** CartItem·Wishlist 엔티티, 장바구니, 찜하기, 알레르기 경고
- **환경:** Spring Boot 4.1.2, Spring MVC, JPA, Thymeleaf, MySQL (로컬 H2), BCrypt, HttpSession

### 주요 기능
- 반려동물 알레르기 정보와 상품 성분을 대조해 팝업·마우스오버로 경고
- 장바구니, 찜하기
- 주문, 리뷰, 관리자 기능

### 화면

| 마이페이지 | 상품 상세 |
|---|---|
| ![마이페이지](images/safepet-1.png) | ![상품 상세](images/safepet-2.png) |
| **장바구니** | **주문 페이지** |
| ![장바구니](images/safepet-3.png) | ![주문 페이지](images/safepet-4.png) |
| **관리자 주문 관리** | **주문 상태 관리** |
| ![관리자 주문 관리](images/safepet-5.png) | ![주문 상태 관리](images/safepet-6.png) |

### 시스템 흐름
`요청 → Controller → Service → Repository(JPA) → MySQL → Thymeleaf 렌더링`

### 핵심 로직: 알레르기 성분 경고
1. 등록된 반려동물의 알레르기 정보와 상품 성분을 대조해 유발 성분을 모두 추출합니다.
2. 경고 팝업에서 계속 담기 또는 취소를 선택합니다.
3. 장바구니에서는 마우스오버 툴팁으로 반려동물별 상세 정보를 확인합니다.

### 트러블슈팅: '담기 취소'해도 상품이 등록되는 문제
- **원인:** 담기와 취소 처리의 분기·동기화 타이밍이 어긋나 등록 로직이 그대로 실행됨
- **해결:** 제어 흐름을 점검해 취소 시 등록 요청이 실행되지 않도록 정리
- **결과:** 의도와 다른 장바구니 등록을 차단하고 데이터 정합성 확보

### 회고
Git 병합 과정에서 충돌과 연동 이슈를 겪었습니다. 병합 후 기능을 다시 테스트하고, 검증 항목을 체크리스트로 만들고, 작업 범위를 사전에 조율하는 것이 개선 방향입니다. 자체 QA를 통해 데이터 정합성과 협업 검증의 중요성을 배웠습니다.

📄 [Safe pet 상세 문서 (Notion)](https://app.notion.com/p/2-SafePet-41acf645579e81a38f03c55bafc1622b?source=copy_link)

---

## 2. 동네픽

**동네 소상공인의 신메뉴·이벤트를 나누는 모바일 로컬 피드 SNS**

- **담당 (풀스택):** 인증·접근 제어, 피드 CRUD, 좋아요·댓글, 작성자 권한 API
- **환경:** Node.js, Express, EJS, HTML, CSS, JavaScript, JWT, bcryptjs

### 주요 기능
- 회원가입, JWT 로그인
- 피드·게시글 CRUD
- 해시태그·가게명 검색
- 좋아요, 댓글

### 화면

| 회원가입 | 로그인 |
|---|---|
| ![회원가입](images/dongnepick-1.png) | ![로그인](images/dongnepick-2.png) |
| **피드** | **게시물 · 댓글** |
| ![피드](images/dongnepick-3.png) | ![게시물과 댓글](images/dongnepick-4.png) |

### 시스템 흐름
`요청 → Router → checkLogin 미들웨어 → Controller → Model → EJS 렌더링` (예외 시 errorhandler)

### 핵심 로직: 로그인 체크와 작성자 권한 검증
- JWT를 쿠키에 담아 인증하고 bcryptjs로 비밀번호를 암호화합니다.
- `checkLogin` 미들웨어로 접근 제어를 공통화합니다.
- 본인이 작성한 게시글만 수정·삭제할 수 있습니다.

### 트러블슈팅: 작성·수정·삭제 후 화면이 다르게 갱신되는 문제
- **원인:** `feedController`·`postModel`의 조건과 `feed.js`·뷰의 상태 판단 조건이 불일치
- **해결:** 상태 갱신 조건과 데이터 반환 기준을 정리하고 예외 입력·누락 처리를 보완
- **결과:** 화면과 실제 데이터가 어긋나는 문제 감소

### 회고
에러 응답 형태가 달라 원인 파악이 어려웠습니다. `errorhandler` 기준으로 처리 흐름을 일원화하는 방향을 세웠고, 상태 갱신·응답 기준은 설계 단계에서 먼저 정해야 한다는 점을 배웠습니다.

---

## 3. 게임 경매장 시세 등록시스템

**시즌별 게임 아이템 시세를 기록하고 비교하는 1인 개발 프로젝트**

- **담당:** 아이템·시세 CRUD, 거래 기록소, 대시보드 전 기능
- **환경:** Python, Django 5.0.3, HTML, JavaScript, Chart.js (CDN)

### 주요 기능
- 아이템·시세 등록 및 빠른 시세 등록
- 최근 거래, 최고가/최저가 조회
- 관심 아이템 9개의 평균·최신 시세 비교 대시보드

### 화면

| 아이템 등록 | 시세 등록 |
|---|---|
| ![아이템 등록](images/auction-1.png) | ![시세 등록](images/auction-2.png) |
| **마이페이지** | **거래 기록소** |
| ![마이페이지](images/auction-3.png) | ![거래 기록소](images/auction-4.png) |

### 시스템 흐름
`요청 → URL 라우팅 → View → Model → Template 렌더링 + Chart.js 시각화`

### 트러블슈팅: 구조를 이해하지 못한 채 작성해 생긴 확장의 한계
- **원인:** 역할 분리와 데이터 흐름의 기준 부족
- **해결:** 코드를 덧붙이는 대신 핵심 흐름을 다시 정리·재구성
- **결과:** 이해하고 설명·수정하기 쉬운 코드를 우선하는 기준 확립

### 회고
설계 없이 기능을 확장해 유지보수가 어려운 구조가 남았습니다. 다시 만든다면 구조와 데이터 흐름을 먼저 설계할 것입니다. 이 시행착오는 이후 프로젝트의 오답노트가 되었습니다.
