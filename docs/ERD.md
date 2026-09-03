# GAMMOA ERD

`src/main/java/platform/game/service/entity/` 의 JPA 엔티티 정의를 기준으로 작성한 ER 다이어그램입니다.
외부 서비스([ERD Cloud](https://www.erdcloud.com/d/phnPQx7Y6eb3PEgD4))가 사라져도 남도록 저장소 안에 둔 사본이며,
실제 스키마는 `spring.jpa.hibernate.ddl-auto=update` 설정에 따라 엔티티 클래스로부터 생성됩니다.

## 전체 관계도

```mermaid
erDiagram
    Member ||--|| MemberProfile : "프로필"
    Member ||--o{ MemberItem : "보유 아이템"
    Member ||--o{ MemberBetting : "베팅 참여"
    Member ||--o{ MemberFavoriteGame : "선호 게임"
    Member ||--o{ MemberRanking : "개인 랭킹"
    Member ||--o{ PointHistory : "포인트 내역"
    Member ||--o{ SigninHistory : "로그인 이력"
    Member ||--o{ Post : "게시글 작성"
    Member ||--o{ Comment : "댓글 작성"
    Member ||--o{ Like : "좋아요"
    Member ||--o{ Ranking : "랭킹 등재"
    Member ||--o{ Battle : "호스트"
    Member ||--o{ Battle : "클라이언트"

    Battle ||--|| BattlePost : "배틀 게시글"
    Battle ||--o{ MemberBetting : "베팅 대상"
    Post ||--|| BattlePost : "게시글 확장"
    Post ||--o{ Comment : "댓글"
    Post ||--o{ Like : "좋아요"
    Comment ||--o{ Like : "좋아요"

    Item ||..o{ MemberItem : "itemCd (논리 FK)"
    Member ||..o{ MemberMatchRecord : "mem_id (논리 FK)"
    Member ||..o{ Report : "memId (논리 FK)"
    Battle ||..o{ Report : "btId (논리 FK)"

    Member {
        long memId PK
        string memUserid "로그인 ID"
        string memPw "BCrypt 해시"
        string memNick
        string memRoleCd "권한 코드 10001~10003"
        string memEmail
        string memSteamid
        string memKakaoid
        int memCurPoint "보유 포인트"
        int memTotalPoint "누적 포인트"
        int memLvl
        int memAttend "출석 수"
        int memTotalGameCnt
        int memGameWinCnt
        int memGameLoseCnt
        string loginKindCd "가입 경로"
        string memCertified "이메일 인증 여부"
        string memCreatedAt
        string memDeletedAt
    }

    MemberProfile {
        long memId PK "Member 공유 PK"
        string profileIntro "자기소개"
        string profileImage
        string profileHeader
        string profileCard
        string ProfileRepBadge "대표 뱃지"
        string ProfileBadgeList "뱃지 슬롯 9칸"
    }

    Battle {
        int btId PK "AUTO_INCREMENT"
        long btHostMemId FK "대결 개설자"
        long btClientMemId FK "대결 상대"
        long btHostMemBetPoint "호스트 측 베팅 총액"
        long btClientMemBetPoint "클라이언트 측 베팅 총액"
        int btHostMemBetCnt
        int btClientMemBetCnt
        date btEndDt "종료 시각"
        string btResult "승패 결과"
        string btState "진행 상태"
    }

    BattlePost {
        int postId PK "Post 공유 PK"
        int btId FK
        string btPostApplicants "신청자 목록"
        date btStartDt
        string gameCd "게임 코드"
        string etcGameNm "기타 게임명"
        date btPostDeadLine "모집 마감"
        int btPostPoint "참가 포인트"
        string btPostPointReceived
        long bettingFinTime "베팅 마감 시각"
    }

    MemberBetting {
        long memId PK
        int btId PK
        int betFlag "0=호스트 / 1=클라이언트"
        int betPoint
        date betAt
        string pointReceived "정산 수령 여부"
        long pointDstb "분배 포인트"
    }

    Post {
        int postId PK
        string boardCd "게시판 코드"
        string postTitle
        string postContent
        int postHit "조회수"
        int postLikeCnt
        int postDislikeCnt
        int postCommentCnt
        int postReportCnt
        string postTags
        long memId FK "작성자"
        date createdAt
        date updatedAt
        date deletedAt
    }

    Comment {
        int commentId PK "AUTO_INCREMENT"
        int postId FK
        long memId FK "작성자"
        string commentContent
        int commentLikeCnt
        int commentDislikeCnt
        int commentGrp "대댓글 그룹"
        int commentRepotCnt "신고 수 (원본 오타 유지)"
        date createdAt
        date updatedAt
        date deletedAt
    }

    Like {
        int postId PK
        int commentId PK
        long memId PK
        string likeYn "Y=좋아요 / N=싫어요"
        date createdAt
    }

    Item {
        int itemCd PK "아이템 코드"
        string itemKindCd "아이템 종류"
        string itemNm
        string itemInfo
        string itemEffect
        int itemCost "구매 포인트"
    }

    MemberItem {
        long memId PK
        int memItemId PK
        int itemCd "보유 아이템 코드"
        string itemApplyYN "장착 여부"
        string boughtAt "구매 시각"
    }

    PointHistory {
        long memId PK
        int pointHistoryId PK
        string pointKindCd "적립/차감 사유 코드"
        int pointCnt "증감량"
        int curPoint "변동 후 보유"
        int totalPoint "변동 후 누적"
        string createdAt
    }

    Ranking {
        int rank PK
        string rank_code PK "랭킹 종류"
        string game_cd PK
        long memId FK
        string rank_update "갱신 시각"
    }

    MemberRanking {
        string rank_code PK "랭킹 종류"
        long memId PK
        int mem_rank "개인 순위"
    }

    MemberMatchRecord {
        string game_cd PK
        long mem_id PK
        int mem_bt_total_game_cnt
        int mem_bt_win_cnt
        int mem_bt_lose_cnt
    }

    MemberFavoriteGame {
        int mem_fav_game_id PK
        long memId PK
        string gameCd
    }

    SigninHistory {
        long memId PK
        long signinHistoryId PK "AUTO_INCREMENT"
        datetime createdAt
        string memIp "접속 IP"
    }

    Report {
        long reportId PK "AUTO_INCREMENT"
        string report_kind "신고 유형"
        string memReportDesc "신고 사유"
        date reportedAt
        int btId "대상 배틀"
        long memId "신고자"
        string reportAttachImg "첨부 이미지"
    }

    CommonCode {
        string cd PK "5자리 코드"
        string jobGbn "코드 구분"
        string cdNm
        string cdDetails
        string remark1
        string remark2
        string remark3
        string remark4
        string remark5
    }

    Crawling {
        int CrawlingId PK "AUTO_INCREMENT"
        string CrawlingTitle
        string CrawlingDate
        string CrawlingImageUrl
        string CrawlingBoardLing "원문 링크 (원본 오타 유지)"
        string CrawlingContent
        string InterfaceYn "연동 여부"
        string CrawlingBoardCd
        string CrawlingPostTag
    }
```

## 도메인별 구성

| 도메인 | 테이블 |
| --- | --- |
| 회원 | `Member`, `MemberProfile`, `SigninHistory`, `MemberFavoriteGame` |
| 배틀 | `Battle`, `BattlePost`, `MemberBetting`, `MemberMatchRecord` |
| 커뮤니티 | `Post`, `Comment`, `Like`, `Report` |
| 포인트 / 상점 | `PointHistory`, `Item`, `MemberItem` |
| 랭킹 | `Ranking`, `MemberRanking` |
| 공통 | `CommonCode`, `Crawling` |

## 읽을 때 참고할 점

**공유 PK 관계**
`MemberProfile`은 `@MapsId`로 `Member`의 PK를 그대로 사용하고, `BattlePost` 역시 `Post`의 `postId`를 PK로 공유합니다. 별도 식별자 없이 부모 행과 1:1로 붙는 구조입니다.

**논리 FK (점선)**
아래 관계는 DB 제약이나 JPA 연관관계 없이 코드 레벨에서만 연결됩니다. 참조 무결성이 보장되지 않으므로 삭제 시 주의가 필요합니다.

- `MemberItem.itemCd` → `Item.itemCd`
- `MemberMatchRecord.mem_id` → `Member.memId`
- `Report.memId` / `Report.btId` → `Member.memId` / `Battle.btId`

**CommonCode 참조**
`CommonCode.cd`는 다음 컬럼들이 코드값으로 참조하지만, 역시 FK 제약 없이 문자열로만 연결됩니다.

`Member.memRoleCd`, `Member.loginKindCd`, `Post.boardCd`, `BattlePost.gameCd`, `PointHistory.pointKindCd`, `Item.itemKindCd`, `Ranking.rank_code`, `MemberRanking.rank_code`

**Battle의 자기참조 두 갈래**
`Battle`은 `btHostMemId`(개설자)와 `btClientMemId`(상대)로 `Member`를 두 번 참조합니다. 다이어그램에서 `Member`—`Battle` 선이 두 개인 이유입니다.

**엔티티가 아닌 클래스**
`AuthRequest`(로그인 요청 DTO)와 `RiotInfo`(Riot API 응답 DTO)는 `@Entity`가 없어 테이블로 생성되지 않으므로 다이어그램에서 제외했습니다.

**날짜 컬럼 타입 불일치**
`Member.memCreatedAt`, `PointHistory.createdAt`, `MemberItem.boughtAt` 등은 `String`으로 선언되어 있고, `Post.createdAt`이나 `Battle.btEndDt`는 `Date`입니다. 같은 성격의 컬럼인데 타입이 갈려 있어 정렬이나 기간 조회 시 주의가 필요합니다.
