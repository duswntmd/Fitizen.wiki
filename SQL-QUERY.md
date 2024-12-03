
# 죄송해요 여러분 전 여기까지 할게요.
- 기존 테이블에 컬럼 추가 시 여기에 임시로 적을게요  너무 복잡해서 . ㅇㅇ
```sql


CREATE TABLE rewards (
    rewardid       NUMBER NOT NULL , -- 고유 식별자
    userid         VARCHAR2(255) NOT NULL,                         -- 유저 ID
    challengeid    NUMBER NOT NULL,                                -- 챌린지 ID
    rewardpoints   NUMBER NOT NULL,                                -- 지급된 포인트
    rewarddate     DATE DEFAULT SYSDATE NOT NULL,                  -- 지급 날짜 (기본값: 현재 날짜)
    CONSTRAINT pkchallengerewards PRIMARY KEY (rewardid),          -- 기본 키 설정
    CONSTRAINT fkparticipation FOREIGN KEY (userid, challengeid)   -- 외래 키 설정
        REFERENCES participation (userid, challengeid) 
                    
);

-- auto-generated definition
create sequence REWARD_SEQ
/













orders 추가  usePoint number 0 
ALTER TABLE challenge
ADD isended NUMBER(1) DEFAULT 0;

ALTER TABLE challenge
ADD isrewarded NUMBER(1) DEFAULT 0;
```
```sql 
Q&A게시판 테이블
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

Q&A 시퀀스
create sequence QNA_SEQ
    nocache
 ```

```sql
Proudct 테이블
(
    PRID    NUMBER not null
        primary key,
    PRNAME  VARCHAR2(255),
    PRPRICE NUMBER,
    PRDESC  VARCHAR2(2000),
    PRIMAGE VARCHAR2(2000),
    STOCK   NUMBER
)

product 시퀀스
create sequence PRODUCT_SEQ
    nocache
```

```sql
CART_ITEM 테이블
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

cart_item 시퀀스
create sequence CART_ITEM_SEQ
```

```sql
트레이너 테이블 awards?->Introduction 컬럼명 변경




ALTER TABLE Trainers
ADD profile_image VARCHAR2(255);

ALTER TABLE Trainers
ADD background_image VARCHAR2(255);
```

```sql
ALTER TABLE TRAINERCONSULTATION
DROP COLUMN ISPAID;

status IN ('REQUESTED', 'APPROVED', 'REJECTED') 채크 조건 하나 제거 
```
```sql
CREATE TABLE orders (
    orderId NUMBER NOT NULL,                    
    userId VARCHAR2(100 CHAR) NOT NULL,           
    impUid VARCHAR2(100 CHAR) NOT NULL,          
    merchantUid VARCHAR2(100 CHAR) NOT NULL,     
    totalPrice NUMBER NOT NULL,                 
    paidAt DATE NOT NULL,                       
    PRIMARY KEY (orderId),                      
    CONSTRAINT fk_users FOREIGN KEY (userId)     
        REFERENCES users(username)                 
);

ALTER TABLE orders ADD is_cancelled NUMBER(1) DEFAULT 0 NOT NULL;


create sequence order_seq
/
```
```sql
CREATE TABLE orderProducts (
    id NUMBER NOT NULL PRIMARY KEY,                         
    orderId NUMBER NOT NULL,                                
    productId NUMBER NOT NULL,                              
    qty NUMBER NOT NULL,                                   
    productName VARCHAR2(255 CHAR) NOT NULL,               
    price NUMBER NOT NULL,                                  
    totalPrice NUMBER NOT null,
    CONSTRAINT fk_order FOREIGN KEY (orderId)              
        REFERENCES orders(orderId),
    CONSTRAINT fk_product FOREIGN KEY (productId)           
        REFERENCES product(prId)
);

create sequence orderPay_seq
/
```



```sql
결제 테이블 
       PAID_AMOUNT      NUMBER        not null, 변경 
    point  nummber not null,   변경
포인트 사영테이블
    SPENT_POINT NUMBER        not null, 컬럼명 변경 
JOINDATE    DATE          not null,
ALTER TABLE challenge
ADD entryPoint NUMBER DEFAULT 0 NOT NULL; -- 참여 포인트 (관리자 챌린지 작성시) 
```
담당 테이블 
jaeho 
* Challenge 
* Users . Trainer 
* Pay
#
담당 테이블 
juseung
* Users 
* Board . Comment
* KakaoMap . Reviews



# CHALLENG
### CHALLENGE 테이블 
```sql
create table CHALLENGE
(
    CHALLENGEID NUMBER           not null
        constraint CHALLENGE_PK
            primary key,
    TITLE       VARCHAR2(255)    not null,
    COVERIMG    VARCHAR2(255),
    STARTDATE   DATE             not null,
    ENDDATE     DATE             not null,
    LIMITUSER   NUMBER           not null,
    CONTENT     VARCHAR2(255)    not null,
    CREATORID   VARCHAR2(255)    not null
        constraint FK_CREATOR
            references USERS,
    MEMBERS     NUMBER default 1 not null,
    UCOVERIMG   VARCHAR2(255)    not null,
    WEEK        NUMBER           not null,
    PROOFCOUNT  NUMBER           not null,
    PROOFDAYS   VARCHAR2(200)    not null,
    CATEGORYID  NUMBER           not null
        constraint CHALLENGE_FK1
            references CHALLCATEGORY
)
```


### CHALLENGE COMMENT 테이블 
```sql 
create table CHALLCOMMENT
(
    COMMENTID       NUMBER not null
        primary key,
    CHALLENGEID     NUMBER
        constraint FK_CHALLENGEID
            references CHALLENGE,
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
```
### CHALLENGE CATEGORY 테이블 
```sql 
create table CHALLCATEGORY
(
    CATEGORYID   NUMBER generated by default on null as identity
        constraint PK_CATEGORY
            primary key,
    CATEGORYNAME VARCHAR2(100) not null
)
```
### PARTICIPATION 테이블 
```sql
create table PARTICIPATION
(
    USERID      VARCHAR2(255) not null
        constraint FK_USER
            references USERS,
    CHALLENGEID NUMBER        not null
        constraint FK_CHALLENGE
            references CHALLENGE,
    constraint PARTICIPATION_PK
        primary key (USERID, CHALLENGEID)
)
```
### MESSAGE 테이블 
```sql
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
)
```
### PROOFSHOT BOARD 테이블 
```sql 
create table PROOFSHOTBOARD
(
    PROOFNUM    NUMBER        not null
        constraint SYS_C008469
            primary key,
    CHALLENGEID NUMBER        not null
        constraint FK_CHALLENGEIDD
            references CHALLENGE,
    USERID      VARCHAR2(255) not null
        constraint FK_USERSIDD
            references USERS,
    PHOTO       VARCHAR2(255) not null,
    TITLE       VARCHAR2(255) not null,
    UPHOTO      VARCHAR2(255) not null
)
```
### PROOF COMMENT 테이블 
```sql 
create table PROOFCOMMENT
(
    PROOFCOMMENTID NUMBER not null
        primary key,
    PROOFNO        NUMBER
        constraint FK_PROOFNO
            references PROOFSHOTBOARD,
    PROOFCOMMENT   VARCHAR2(1000),
    COMMENTDATE    DATE default SYSDATE,
    AUTHOR         VARCHAR2(255),
    CHALLID        NUMBER,
    constraint USERID
        foreign key (AUTHOR, CHALLID) references PARTICIPATION
)
```
### PHOTO VERIFICATION 테이블 
```sql
create table PHOTOVERIFICATION
(
    PROOFNUM    NUMBER        not null
        constraint FK_PROOF_NUM
            references PROOFSHOTBOARD,
    VERIFIERID  VARCHAR2(255) not null,
    CHALLENGEID NUMBER,
    constraint UNIQUE_PROOF_VERIFIER
        unique (PROOFNUM, VERIFIERID),
    constraint VERIFIERID
        foreign key (VERIFIERID, CHALLENGEID) references PARTICIPATION
)
```
### TRAINER CONSULTATION 테이블 
```sql 
create table TRAINERCONSULTATION
(
    USERID    VARCHAR2(255)                     not null
        references USERS,
    TRAINERNO NUMBER                            not null
        references TRAINERS,
    STATUS    VARCHAR2(100) default 'REQUESTED' not null
        check (status IN ('REQUESTED', 'APPROVED', 'REJECTED', 'EXPIRED')),
    ISPAID    CHAR          default 'N'         not null
        check (isPaid IN ('Y', 'N')),
    CONSULTID NUMBER                            not null
        constraint TRAINERCONSULTATION_PK
            primary key,
    constraint TRAINERCONSULTATION_UK1
        unique (USERID, TRAINERNO)
)
```
### CONSULT MESSAGE 테이블 
```sql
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
```
# USER
### USERS 테이블
```sql 
create table USERS
(
    USERNAME   VARCHAR2(100) not null
        constraint PK_USER
            primary key,
    PASSWORD   VARCHAR2(100) not null,
    NAME       VARCHAR2(100) not null,
    EMAIL      VARCHAR2(100) not null,
    BIRTH      DATE          not null,
    REG_DATE   DATE default SYSDATE,
    UP_DATE    DATE,
    IS_TRAINER CHAR
        constraint CK_IS_TRAINER
            check (IS_TRAINER IN ('Y', 'N')),
    ENABLED    NUMBER(1)
        constraint USERS_CHECK_ENABLED
            check (ENABLED IN (1, 0))
)
```
### AUTHORITIES 테이블
```sql 
create table AUTHORITIES
(
    USERNAME  VARCHAR2(50)
        constraint FK_AUTHORITIES_USERS
            references USERS,
    AUTHORITY VARCHAR2(50)
)
```

### TRAINERS 테이블
```sql 
create table TRAINERS
(
    TRAINERNO      NUMBER           not null
        primary key,
    USERID         VARCHAR2(100)    not null
        unique
        constraint FK_USERTRAIN
            references USERS,
    WORKPLACENAME  VARCHAR2(100)    not null,
    LOCATION       VARCHAR2(200)    not null,
    WORKYEARS      NUMBER           not null,
    AWARDS         VARCHAR2(500),
    APPROVED       CHAR default 'N' not null,
    ZIPCODE        NUMBER           not null,
    LOCATIONDETAIL VARCHAR2(200)    not null
)
```
# PAY
### PAYMENT 테이블 
```sql
create table PAYMENT
(
    PAYMENTID   NUMBER        not null
        primary key,
    USERID      VARCHAR2(255) not null
        references USERS,
    IMPUID      VARCHAR2(255) not null,
    MERCHANTUID VARCHAR2(255) not null,
    PAIDAMOUNT      NUMBER        not null,
    point  nummber not null,
    PAIDAT      DATE          not null
)
```
### SPENDINGPOINT 테이블 
```sql
create table SPENDINGPOINT
(
    SPENDINGID   NUMBER        not null
        primary key,
    USERID       VARCHAR2(255) not null
        references USERS,
    SPENT_POINT NUMBER        not null,
    SPENTAT      DATE          not null
)
```
# BOARD
### BOARD 테이블 
```sql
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
```
### FILES 테이블 
```sql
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
```
### BOARD_LIKES 테이블 
```sql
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
```

### BOARD_COMMENT 테이블 
```sql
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
```

# REVIEWS 
### REVIEWS 테이블 
```sql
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
```

### PLACES 테이블 
```sql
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
```

# SEQ 

# Chall
### CHALL시퀀스
```sql
(
    create sequence CHALL_SEQ
    nocache
)
```

# ChallComment
### CHALLCOMMENT시퀀스
```sql
(
    create sequence CHALLCOMMENT_SEQ
    nocache
)
```

# Trainer
### TRAINER시퀀스
```sql
(
    create sequence TRAINER_SEQ
    nocache
)
```

# Payment
### PAYMENT시퀀스
```sql
(
    create sequence PAYMENT_SEQ
)
```

# Proof
### PROOF시퀀스
```sql
(
    create sequence PROOF_SEQ
    nocache
)
```

# ProofComment
### PROOFCOMMENT시퀀스
```sql
(
    create sequence PROOFCOMMENT_SEQ
    nocache
)
```

# Board
### BOARD시퀀스
```sql
(
    create sequence BOARD_SEQ
    nocache
)
```

# Board_Likes
### BOARD_LIKES시퀀스
```sql
(
    create sequence BOARD_LIKES_SEQ
    nocache
)
```

# Board_Comment
### BOARD_COMMENT시퀀스
```sql
(
    create sequence BOARD_COMMENT_SEQ
)
```

# Files
### FILES시퀀스
```sql
(
    create sequence FILES_SEQ
    nocache
)
```

# Reviews
### REVIEWS시퀀스
```sql
(
    create sequence REVIEWS_SEQ
)
```

#


### 채팅 메세지
```sql
(
    create sequence msg_seq_SEQ
)
```
### 채팅 알림 태이블 
```sql 
create table CHALLALIM
(
    ALIMID    NUMBER        not null
        primary key,
    USERID    VARCHAR2(100) not null,
    MESSAGEID NUMBER        not null
        constraint FK_CHALLALIM_MESSAGE
            references MESSAGE,
    SEEN      NUMBER(1) default 0
)
create sequence ALIM_SEQ
/

```
```sql

 -- 상담 메시지 알림 테이블 정의
CREATE TABLE CONSULTALIM
(
    ALIMID    NUMBER        NOT NULL  -- 알림 고유 ID
        PRIMARY KEY,
    USERID    VARCHAR2(100) NOT NULL,  -- 알림을 받을 사용자 ID
    MESSAGEID NUMBER        NOT NULL   -- 관련 메시지 ID
        CONSTRAINT FK_CONSULTALIM_MESSAGE
            REFERENCES CONSULTMESSAGE, -- CONSULTMESSAGE 테이블의 MESSAGEID를 참조
    SEEN      NUMBER(1) DEFAULT 0      -- 메시지 읽음 여부 (0: 안 읽음, 1: 읽음)
);

```