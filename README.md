### 프로젝트 소개
<hr>

게이머들의 대결 맞춤 플랫폼

### 기술
<hr>

+ 언어 : JAVA, javascript, css, html
+ 프레임워크 : SpringBoot, Spring JPA
+ DB : mariadb
+ 템플릿 엔진 : thymeleaf
+ API :  Steam Web APIs, Kakao REST API
+ 서버 및 배포: AWS EC2 Linux

### 기간 / 인원
<hr>

(2023.12~2024.2) 5인 팀 프로젝트

### 기능
<hr>

+ 게임 내 PVP 요소에 대한 사용자의 게시글 작성, 인원 모집, 참가
+ 사이트 내 활동으로 얻은 포인트로 배틀에 베팅
+ 포인트를 사용해 사이트 내 꾸밈 요소 획득 가능
+ 게시글 작성 및 댓글 등 기본적인 커뮤니티 기능

### 설계 문서
<hr>

+ [ERD](docs/ERD.md) — 엔티티 기준 ER 다이어그램 (저장소 내 사본)
+ [ERD Cloud 원본](https://www.erdcloud.com/d/phnPQx7Y6eb3PEgD4)
+ [I.A.](docs/IA.md) — 화면 구조 설계서 (저장소 내 사본)
+ [I.A. 원본](https://docs.google.com/spreadsheets/d/e/2PACX-1vSH_g8bsgR4myaNRF_1J5lAC4tiW9WCoZ3_qyuEv2L5nE_7Gsw2ahzwF4osLGxhecoi7zmQilw5zoRx/pubhtml)

### 화면 구성
<hr>

+ **HOME** : 메인 페이지, 진행 중인 배틀 및 랭킹 노출
+ **LOGIN** : 로그인 / 회원가입 / 이메일 인증번호 발송
+ **BATTLE** : 배틀 게시글 목록, 글쓰기, 대결 신청 및 수락, 포인트 베팅
+ **PROFILE** : 프로필 카드 및 전적 조회
+ **WALLET** : 포인트 내역 관리
+ **RANKING** : 레벨 / 승률 / 포인트 랭킹
+ **SHOP** : 포인트로 꾸밈 요소 구매

### 실행 방법
<hr>

1. `src/main/resources/properties/env.properties` 생성 후 아래 값 설정

   | 키 | 용도 |
   | --- | --- |
   | `properties.DBHOST` / `properties.DBUSER` / `properties.DBPASS` | MariaDB 접속 정보 |
   | `properties.spring.mail.port` / `username` / `password` | 인증 메일 발송 계정 |
   | `jwt.secret` | JWT 서명 키 |
   | `domain` | 서비스 도메인 (카카오 리다이렉트 URI와 일치해야 함) |
   | `kakao.clientid` | Kakao REST API 앱 키 |
   | `steamWebApiKey` | Steam Web API 키 |

2. MariaDB 인스턴스 준비 (스키마는 `ddl-auto=update`로 자동 생성)
3. `./mvnw spring-boot:run`
