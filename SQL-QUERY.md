1. USERS
   - 사용자 계정 정보를 저장하는 테이블. (아이디, 비밀번호, 이메일 등)

2. TRAINERS
   - 트레이너 정보를 저장하는 테이블. (근무지, 경력, 소개 등)

3. PAYMENT
   - 사용자 결제 정보를 저장하는 테이블. (결제 금액, 결제 날짜 등)

4. SPENDINGPOINT
   - 사용자가 포인트를 사용한 기록을 저장하는 테이블. (사용 포인트, 사용 날짜 등)

5. BOARD
   - 게시판의 게시글 정보를 저장하는 테이블. (제목, 내용, 작성자 등)

6. FILES
   - 게시글에 첨부된 파일 정보를 저장하는 테이블. (파일명, 크기, 유형 등)

7. BOARD_LIKES
   - 게시글 좋아요 정보를 저장하는 테이블. (게시글 번호, 사용자 ID)

8. BOARD_COMMENT
   - 게시글에 달린 댓글 정보를 저장하는 테이블. (내용, 작성자, 작성 날짜 등)

9. PLACES
   - 장소 정보를 저장하는 테이블. (이름, 주소, 이미지 등)

10. REVIEWS
    - 장소에 대한 사용자 리뷰를 저장하는 테이블. (리뷰 내용, 평점 등)

11. CHALLCATEGORY
    - 챌린지 카테고리 정보를 저장하는 테이블. (카테고리 ID, 이름)

12. CHALLENGE
    - 챌린지 정보를 저장하는 테이블. (제목, 시작/종료 날짜, 참가자 수 등)

13. PARTICIPATION
    - 사용자가 챌린지에 참여한 정보를 저장하는 테이블. (참여 날짜, 사용자 ID 등)

14. MESSAGE
    - 사용자 간 메시지 정보를 저장하는 테이블. (보낸 사람, 내용, 보낸 날짜 등)

15. PROOFSHOTBOARD
    - 챌린지 인증 게시판 정보를 저장하는 테이블. (인증 사진, 제목 등)

16. PROOFCOMMENT
    - 인증 게시판 댓글 정보를 저장하는 테이블. (댓글 내용, 작성자 등)

17. PHOTOVERIFICATION
    - 인증 사진 검증 정보를 저장하는 테이블. (검증자 ID, 챌린지 ID 등)

18. TRAINERCONSULTATION
    - 트레이너 상담 요청 및 상태 정보를 저장하는 테이블. (상태: 요청, 승인 등)

19. CONSULTMESSAGE
    - 트레이너 상담 중 주고받은 메시지 정보를 저장하는 테이블. (내용, 보낸 날짜 등)

20. CHALLCOMMENT
    - 챌린지 댓글 정보를 저장하는 테이블. (내용, 작성자, 작성 날짜 등)

21. CHALLALIM
    - 챌린지 알림 정보를 저장하는 테이블. (알림 메시지, 읽음 여부)

22. AUTHORITIES
    - 사용자 권한 정보를 저장하는 테이블. (사용자 이름, 권한)

23. CONSULTALIM
    - 트레이너 상담 알림 정보를 저장하는 테이블. (메시지, 읽음 여부)

24. PRODUCT
    - 상품 정보를 저장하는 테이블. (이름, 가격, 설명 등)

25. CART_ITEM
    - 장바구니 항목 정보를 저장하는 테이블. (상품 ID, 수량, 가격 등)

26. ORDERS
    - 주문 정보를 저장하는 테이블. (총 금액, 결제 상태, 취소 여부 등)

27. ORDERPRODUCTS
    - 주문 상품 상세 정보를 저장하는 테이블. (상품 이름, 개수, 총 금액 등)

28. REWARDS
    - 챌린지 보상 정보를 저장하는 테이블. (보상 포인트, 날짜 등)

29. QNABOARD
    - Q&A 게시판 정보를 저장하는 테이블. (제목, 내용, 작성자 등)

30. VIDEO_ANALYSIS
    - 사용자 동영상 분석 정보를 저장하는 테이블. (결과, URL 등)


```sql
create table USERS
(
    USERNAME   VARCHAR2(100)        not null,
    PASSWORD   VARCHAR2(100)        not null,
    NAME       VARCHAR2(100)        not null,
    EMAIL      VARCHAR2(100)        not null,
    BIRTH      DATE                 not null,
    REG_DATE   DATE default SYSDATE not null,
    UP_DATE    DATE,
    IS_TRAINER CHAR default 'N'     not null
        constraint CK_IS_TRAINER
            check (IS_TRAINER IN ('Y', 'N')),
    ENABLED    NUMBER(1)
        constraint USERS_CHECK_ENABLED
            check (ENABLED IN (1, 0)),
    primary key (ID)
)
/

create table TRAINERS
(
    TRAINERNO        NUMBER           not null
        primary key,
    USERID           VARCHAR2(100)    not null
        unique
        constraint FK_USERTRAIN
            references USERS,
    WORKPLACENAME    VARCHAR2(100)    not null,
    LOCATION         VARCHAR2(200)    not null,
    WORKYEARS        NUMBER           not null,
    INTRODUCTION     VARCHAR2(1500),
    APPROVED         CHAR default 'N' not null,
    ZIPCODE          NUMBER           not null,
    LOCATIONDETAIL   VARCHAR2(200)    not null,
    PROFILE_IMAGE    VARCHAR2(255),
    BACKGROUND_IMAGE VARCHAR2(255)
)
/

create table PAYMENT
(
    PAYMENTID   NUMBER        not null
        primary key,
    USERID      VARCHAR2(255) not null
        references USERS,
    IMPUID      VARCHAR2(255) not null,
    MERCHANTUID VARCHAR2(255) not null,
    PAID_AMOUNT NUMBER        not null,
    PAIDAT      DATE          not null,
    POINT       NUMBER        not null
)
/

create table SPENDINGPOINT
(
    SPENDINGID  NUMBER        not null
        primary key,
    USERID      VARCHAR2(255) not null
        references USERS,
    SPENT_POINT NUMBER        not null,
    SPENTAT     DATE          not null,
    STATUS      NUMBER default 0,
    DETAIL      VARCHAR2(50)
)
/

create table BOARD
(
    BNO      NUMBER                 not null
        constraint PK_BOARD
            primary key,
    TITLE    VARCHAR2(255)          not null,
    CONTENT  VARCHAR2(4000)         not null,
    REG_DATE DATE   default SYSDATE not null,
    HITS     NUMBER default 0       not null,
    UP_DATE  DATE,
    AUTHOR   VARCHAR2(255)          not null
        constraint FK_BOARD_AUTHOR
            references USERS
)
/

create table FILES
(
    FNUM        NUMBER not null
        primary key,
    BNO         NUMBER not null
        constraint FK_FILES_BOARD
            references BOARD,
    REALNAME    VARCHAR2(255),
    UUIDNAME    VARCHAR2(255),
    FSIZE       NUMBER,
    FTYPE       VARCHAR2(50),
    YOUTUBE_URL VARCHAR2(255)
)
/

create table BOARD_LIKES
(
    ID      NUMBER not null
        primary key,
    BNO     NUMBER
        references BOARD,
    USER_ID VARCHAR2(255)
        references USERS,
    unique (BNO, USER_ID)
)
/

create table BOARD_COMMENT
(
    BNO        NUMBER         not null
        references BOARD,
    CNO        NUMBER         not null
        primary key,
    PCNO       NUMBER,
    COMMENTS   VARCHAR2(1000) not null,
    COMMENTER  VARCHAR2(255)  not null
        references USERS,
    REG_DATE   DATE      default SYSDATE,
    UP_DATE    DATE      default SYSDATE,
    IS_DELETED NUMBER(1) default 0
)
/

create table PLACES
(
    ID          NUMBER        not null
        primary key,
    NAME        VARCHAR2(100) not null,
    ADDRESS     VARCHAR2(200),
    PHONE       VARCHAR2(20),
    ROADADDRESS VARCHAR2(200),
    IMAGEURL    VARCHAR2(500)
)
/

create table REVIEWS
(
    ID           NUMBER        not null
        primary key,
    CONTENT      VARCHAR2(500) not null,
    RATING       NUMBER(1)
        check (RATING BETWEEN 1 AND 5),
    USER_ID      VARCHAR2(50)
        references USERS,
    PLACE_ID     NUMBER
        references PLACES,
    CREATED_DATE DATE default SYSDATE
)
/

create table CHALLCATEGORY
(
    CATEGORYID   NUMBER generated by default on null as identity
        constraint PK_CATEGORY
            primary key,
    CATEGORYNAME VARCHAR2(100) not null
)
/

create table CHALLENGE
(
    CHALLENGEID NUMBER              not null
        constraint CHALLENGE_PK
            primary key,
    TITLE       VARCHAR2(255)       not null,
    COVERIMG    VARCHAR2(255),
    STARTDATE   DATE                not null,
    ENDDATE     DATE                not null,
    LIMITUSER   NUMBER              not null,
    CONTENT     VARCHAR2(255)       not null,
    CREATORID   VARCHAR2(255)       not null
        constraint FK_CREATOR
            references USERS,
    MEMBERS     NUMBER    default 1 not null,
    UCOVERIMG   VARCHAR2(255)       not null,
    WEEK        NUMBER              not null,
    PROOFCOUNT  NUMBER              not null,
    PROOFDAYS   VARCHAR2(200)       not null,
    CATEGORYID  NUMBER              not null
        constraint CHALLENGE_FK1
            references CHALLCATEGORY,
    ENTRYPOINT  NUMBER    default 0 not null,
    ISENDED     NUMBER(1) default 0,
    ISREWARDED  NUMBER(1) default 0
)
/

create table PARTICIPATION
(
    USERID      VARCHAR2(255) not null
        constraint FK_USER
            references USERS,
    CHALLENGEID NUMBER        not null
        constraint FK_CHALLENGE
            references CHALLENGE
                on delete cascade,
    JOINDATE    DATE          not null,
    constraint PARTICIPATION_PK
        primary key (USERID, CHALLENGEID)
)
/

create table MESSAGE
(
    MESSAGEID NUMBER        not null
        primary key,
    SENDERID  VARCHAR2(100) not null
        references USERS,
    MESSAGE   VARCHAR2(300),
    SENTAT    TIMESTAMP(6) default CURRENT_TIMESTAMP,
    ROOMID    NUMBER        not null,
    IMG       VARCHAR2(255),
    UIMG      VARCHAR2(255),
    constraint ROOMID
        foreign key (SENDERID, ROOMID) references PARTICIPATION
            on delete cascade
)
/

create table PROOFSHOTBOARD
(
    PROOFNUM    NUMBER        not null
        constraint SYS_C008469
            primary key,
    CHALLENGEID NUMBER        not null
        constraint FK_CHALLENGEIDD
            references CHALLENGE
                on delete cascade,
    USERID      VARCHAR2(255) not null
        constraint FK_USERSIDD
            references USERS,
    PHOTO       VARCHAR2(255) not null,
    TITLE       VARCHAR2(255) not null,
    UPHOTO      VARCHAR2(255) not null
)
/

create table PROOFCOMMENT
(
    PROOFCOMMENTID NUMBER not null
        primary key,
    PROOFNO        NUMBER
        constraint FK_PROOFNO
            references PROOFSHOTBOARD
                on delete cascade,
    PROOFCOMMENT   VARCHAR2(1000),
    COMMENTDATE    DATE default SYSDATE,
    AUTHOR         VARCHAR2(255),
    CHALLID        NUMBER,
    constraint USERID
        foreign key (AUTHOR, CHALLID) references PARTICIPATION
)
/

create table PHOTOVERIFICATION
(
    PROOFNUM    NUMBER        not null
        constraint FK_PROOF_NUM
            references PROOFSHOTBOARD
                on delete cascade,
    VERIFIERID  VARCHAR2(255) not null,
    CHALLENGEID NUMBER,
    constraint UNIQUE_PROOF_VERIFIER
        unique (PROOFNUM, VERIFIERID),
    constraint VERIFIERID
        foreign key (VERIFIERID, CHALLENGEID) references PARTICIPATION
)
/

create table TRAINERCONSULTATION
(
    USERID    VARCHAR2(255)                     not null
        references USERS,
    TRAINERNO NUMBER                            not null
        references TRAINERS,
    STATUS    VARCHAR2(100) default 'REQUESTED' not null
        constraint SYS_C008434
            check (status IN ('REQUESTED', 'APPROVED', 'REJECTED')),
    CONSULTID NUMBER                            not null
        constraint TRAINERCONSULTATION_PK
            primary key,
    constraint TRAINERCONSULTATION_UK1
        unique (USERID, TRAINERNO)
)
/

create table CONSULTMESSAGE
(
    MESSAGEID NUMBER        not null
        primary key,
    SENDERID  VARCHAR2(300) not null
        references USERS,
    MESSAGE   VARCHAR2(300),
    SENTAT    TIMESTAMP(6) default CURRENT_TIMESTAMP,
    CONSULTID NUMBER        not null
        references TRAINERCONSULTATION,
    IMG       VARCHAR2(255),
    UIMG      VARCHAR2(255)
)
/

create table CHALLCOMMENT
(
    COMMENTID       NUMBER not null
        primary key,
    CHALLENGEID     NUMBER
        constraint FK_CHALLENGEID
            references CHALLENGE
                on delete cascade,
    USERID          VARCHAR2(100)
        constraint FK_USERSID
            references USERS,
    CHALLCOMMENT    CLOB,
    COMMENTDATE     DATE default SYSDATE,
    PARENTCOMMENTID NUMBER
        constraint FK_PARENT_COMMENT
            references CHALLCOMMENT
                on delete cascade
)
/

create table CHALLALIM
(
    ALIMID    NUMBER        not null
        primary key,
    USERID    VARCHAR2(100) not null,
    MESSAGEID NUMBER        not null
        constraint FK_CHALLALIM_MESSAGE
            references MESSAGE
                on delete cascade,
    SEEN      NUMBER(1) default 0
)
/

create table AUTHORITIES
(
    USERNAME  VARCHAR2(50)
        constraint FK_AUTHORITIES_USERS
            references USERS,
    AUTHORITY VARCHAR2(50)
)
/

create table CONSULTALIM
(
    ALIMID    NUMBER        not null
        primary key,
    USERID    VARCHAR2(100) not null,
    MESSAGEID NUMBER        not null
        constraint FK_CONSULTALIM_MESSAGE
            references CONSULTMESSAGE,
    SEEN      NUMBER(1) default 0 -- 메시지 읽음 여부 (0: 안 읽음, 1: 읽음)
)
/

create table PRODUCT
(
    PRID    NUMBER not null
        primary key,
    PRNAME  VARCHAR2(255),
    PRPRICE NUMBER,
    PRDESC  VARCHAR2(2000),
    PRIMAGE VARCHAR2(2000),
    STOCK   NUMBER
)
/

create table CART_ITEM
(
    CART_ID       NUMBER        not null
        primary key,
    PRODUCT_ID    NUMBER        not null
        constraint PROD_ID
            references PRODUCT,
    QTY           NUMBER        not null,
    PRICE         NUMBER        not null,
    USER_ID       VARCHAR2(255) not null,
    PRODUCT_NAME  VARCHAR2(255) not null,
    PRODUCT_PRICE NUMBER        not null
)
/

create table ORDERS
(
    ORDERID      NUMBER              not null
        primary key,
    USERID       VARCHAR2(100 char)  not null
        constraint FK_USERS
            references USERS,
    IMPUID       VARCHAR2(100 char)  not null,
    MERCHANTUID  VARCHAR2(100 char)  not null,
    TOTALPRICE   NUMBER              not null,
    PAIDAT       DATE                not null,
    IS_CANCELLED NUMBER(1) default 0 not null,
    USEPOINT     NUMBER    default 0
)
/

create table ORDERPRODUCTS
(
    ID          NUMBER             not null
        primary key,
    ORDERID     NUMBER             not null
        constraint FK_ORDER
            references ORDERS,
    PRODUCTID   NUMBER             not null
        constraint FK_PRODUCT
            references PRODUCT,
    QTY         NUMBER             not null,
    PRODUCTNAME VARCHAR2(255 char) not null,
    PRICE       NUMBER             not null,
    TOTALPRICE  NUMBER             not null
)
/

create table REWARDS
(
    REWARDID     NUMBER               not null
        constraint PKCHALLENGEREWARDS
            primary key,
    USERID       VARCHAR2(255)        not null,
    CHALLENGEID  NUMBER               not null,
    REWARDPOINTS NUMBER               not null,
    REWARDDATE   DATE default SYSDATE not null,
    constraint FKPARTICIPATION
        foreign key (USERID, CHALLENGEID) references PARTICIPATION
)
/

create table QNABOARD
(
    QID      NUMBER not null
        constraint QNABOARD_PK
            primary key,
    TITLE    VARCHAR2(120),
    AUTHOR   VARCHAR2(50),
    CONTENTS VARCHAR2(2000),
    COMMENTS VARCHAR2(2000),
    QDATE    DATE
)
/

create table VIDEO_ANALYSIS
(
    VNUM          NUMBER        not null
        primary key,
    USERID        VARCHAR2(50)  not null
        constraint FK_USERID
            references USERS
                on delete cascade,
    REALVIDEONAME VARCHAR2(255) not null,
    UUIDVIDEONAME VARCHAR2(255) not null,
    AIVIDEOURL    VARCHAR2(255),
    VIDEORESULT   CLOB,
    REGDATE       DATE default SYSDATE,
    AIANSWER      VARCHAR2(4000)
)
/
```
### 시퀸스 
```sql
create sequence CHALL_SEQ
    nocache
/

create sequence CHALLCOMMENT_SEQ
    nocache
/

create sequence TRAINER_SEQ
    nocache
/

create sequence PAYMENT_SEQ
/

create sequence PROOF_SEQ
    nocache
/

create sequence PROOFCOMMENT_SEQ
    nocache
/

create sequence BOARD_SEQ
    nocache
/

create sequence BOARD_LIKES_SEQ
    nocache
/

create sequence BOARD_COMMENT_SEQ
/

create sequence FILES_SEQ
    nocache
/

create sequence REVIEWS_SEQ
/

create sequence MSG_SEQ
/

create sequence CONSULT_SEQ
/

create sequence ALIM_SEQ
/

create sequence TMSG_SEQ
/

create sequence CALIM_SEQ
/

create sequence SPENT_SEQ
/

create sequence CART_ITEM_SEQ
/

create sequence PRODUCT_SEQ
    nocache
/

create sequence ORDERPAY_SEQ
/

create sequence ORDER_SEQ
/

create sequence REWARD_SEQ
/

create sequence QNA_SEQ
    nocache
/

create sequence SEQ_VIDEO_ANALYSIS
    nocache
/ 
```
