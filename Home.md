
## DDL
### CHALLENG 테이블 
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
### USERS 테이블 
```sql 
create table USERS
(
    ID         VARCHAR2(100)        not null
        primary key,
    PWD        VARCHAR2(100)        not null,
    NAME       VARCHAR2(100)        not null,
    EMAIL      VARCHAR2(100)        not null,
    BIRTH      DATE                 not null,
    REG_DATE   DATE default SYSDATE not null,
    UP_DATE    DATE,
    IS_TRAINER CHAR default 'N'     not null
        constraint CK_IS_TRAINER
            check (IS_TRAINER IN ('Y', 'N'))
)
```

## DML 