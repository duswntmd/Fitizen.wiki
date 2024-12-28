# API 명세서

## 목차
***

1. [BOARD](#BOARD)
2. [Payment](#Payment)
3. [Chat](#Chat)
4. [Admin](#Admin)
5. [Trainer](#Trainer)
6. [CHALLENGE](#CHALLENGE)
7. [QnA](#QnA)
8. [운동추천](#운동추천)
9. [상점](#상점)
10. [장바구니](#장바구니)

---
### BOARD

### **Base Path:** `/board`

| Index | 기능             | HTTP Method | 요청 URL             | Request                                   | Description                              |
|:-----:|------------------|-------------|----------------------|-------------------------------------------|------------------------------------------|
| 0     | 게시판 목록 조회  | GET         | `/board/list`        | `?pageNum=1&pageSize=5`                  | - 유저가 작성한 게시글 목록 <br> - 페이지네이션 제공 |
| 1     | 게시판 검색       | GET         | `/board/search`      | `?searchType=title&keyword=test&pageNum=1&pageSize=5` | - 제목, 내용, 작성자 검색 기능 제공 |
| 2     | 게시판 작성       | POST        | `/board/write`       | `{ "title": "제목", "content": "내용", "files": [...], "youtubeUrls": [...] }` | - 게시글 작성 <br> - 파일 및 유튜브 URL 첨부 가능 |
| 3     | 게시판 상세 조회  | GET         | `/board/view/{bno}`  | Path: `bno`                              | - 특정 게시글의 상세 정보 조회 |
| 4     | 게시판 수정       | POST        | `/board/edit`        | `{ "bno": 123, "title": "수정 제목", "content": "수정 내용", "files": [...], "deleteFiles": [...], "youtubeUrls": [...] }` | - 게시글 수정 <br> - 첨부 파일 및 URL 수정 |
| 5     | 게시판 삭제       | POST        | `/board/delete/{bno}`| Path: `bno`                              | - 게시글 삭제 |
| 6     | 좋아요 추가       | POST        | `/board/like`        | `{ "bno": 123 }`                         | - 특정 게시글에 좋아요 추가 |
| 7     | 좋아요 취소       | POST        | `/board/unlike`      | `{ "bno": 123 }`                         | - 특정 게시글의 좋아요 취소 |
| 8     | 좋아요 수 조회    | GET         | `/board/like-count`  | `?bno=123`                               | - 특정 게시글의 좋아요 수 조회 |
| 9     | 파일 다운로드     | GET         | `/board/download/{fnum}` | Path: `fnum`                             | - 첨부 파일 다운로드 |
|||||||
---
<br>
<br>
<br>


---
### BOARD COMMENTS

### **Base Path:** `/comments`

| Index | 기능         | HTTP Method | 요청 URL           | Request                                     | Description                            |
|:-----:|--------------|-------------|--------------------|---------------------------------------------|----------------------------------------|
| 0     | 댓글 조회     | GET         | `/comments/list`   | `?bno={게시글 번호}`                      | - 특정 게시글의 댓글 목록을 조회합니다. |
| 1     | 댓글 추가     | POST        | `/comments/add`    | `{ "bno": 123, "content": "댓글 내용" }`   | - 댓글 작성자가 세션 사용자와 동일해야 합니다. |
| 2     | 댓글 수정     | POST        | `/comments/edit`   | `{ "cno": 123, "content": "수정된 내용" }` | - 댓글 작성자가 세션 사용자와 동일해야 수정 가능. |
| 3     | 댓글 삭제     | POST        | `/comments/delete` | `?cno={댓글 번호}`                        | - 댓글 작성자가 세션 사용자와 동일해야 삭제 가능. |

---
<br>
<br>
<br>


---
### KAKAO MAP

### **Base Path:** `/kakao`

| Index | 기능                 | HTTP Method | 요청 URL                  | Request Parameters / Body                                      | Description                                                                 |
|:-----:|----------------------|-------------|---------------------------|----------------------------------------------------------------|-----------------------------------------------------------------------------|
| 0     | 지도 페이지 표시      | GET         | `/kakao/listmap`          | -                                                              | 지도 페이지로 이동                                                         |
| 1     | 운동 키워드로 지도 조회 | GET         | `/kakao/map`              | `?exercise={운동 종류}`                                       | 운동 키워드 기반 지도 페이지 이동 (헬스, 요가, 농구 등)                     |
| 2     | 장소 리뷰 상세 조회    | POST        | `/kakao/reviewDetail`     | `placeId`, `place_name`, `road_address_name`, `address_name`, `phone` | 장소 정보와 리뷰 세부 정보를 표시                                            |
| 3     | 장소 리뷰 상세 조회    | GET         | `/kakao/reviewDetail/{placeId}` | Path: `placeId`                                               | 장소 ID로 리뷰 세부 정보를 표시                                             |
| 4     | 리뷰 추가             | POST        | `/kakao/addReview`        | `placeId`, `content`, `rating`                                | 장소에 리뷰 추가 (로그인된 사용자만 가능)                                   |
| 5     | 리뷰 수정 폼 조회      | GET         | `/kakao/editReview/{reviewId}` | Path: `reviewId`                                              | 특정 리뷰 수정 페이지 표시 (권한 확인 포함)                                  |
| 6     | 리뷰 수정             | POST        | `/kakao/editReview`       | `placeId`, `reviewId`, `content`, `rating`                    | 특정 리뷰 수정 (권한 확인 포함)                                             |
| 7     | 리뷰 삭제             | POST        | `/kakao/deleteReview`     | `reviewId`                                                    | 특정 리뷰 삭제 (권한 확인 포함)                                             |

---
<br>
<br>
<br>

---
### LOGIN

### **Base Path:** `/login`
| Index | 기능           | HTTP Method | 요청 URL      | Request Parameters / Body  | Description                                           |
|:-----:|----------------|-------------|---------------|----------------------------|-------------------------------------------------------|
| 0     | 로그인 페이지   | GET         | `/login`      | -                          | 로그인 폼 페이지로 이동. 이전 페이지 정보를 세션에 저장 |
| 1     | 로그아웃       | GET         | `/logout`     | -                          | 세션 종료 후 홈 페이지(`/`)로 리다이렉트                |

---
<br>
<br>
<br>


---
### REGISTER

### **Base Path:** `/register`

| Index | 기능                 | HTTP Method | 요청 URL            | Request Parameters / Body                                           | Description                                             |
|:-----:|----------------------|-------------|---------------------|---------------------------------------------------------------------|---------------------------------------------------------|
| 0     | 회원가입 폼 표시      | GET         | `/register/add`     | -                                                                   | 회원가입 폼 페이지로 이동                               |
| 1     | 회원가입 처리         | POST        | `/register/add`     | `User` 객체 (JSON Body)                                             | 유효성 검사 및 중복 확인 후 회원가입 처리               |
| 2     | 사용자 정보 수정 폼    | GET         | `/register/updateuser` | 세션 사용자 정보                                                    | 사용자 정보 수정 폼 페이지로 이동                       |
| 3     | 사용자 정보 수정       | POST        | `/register/updateuser` | `pwd`, `name`, `email`, `birth`                                     | 사용자 정보 수정 (세션 사용자 정보 기준)                |
| 4     | 회원탈퇴 폼 표시       | GET         | `/register/deleteuser` | -                                                                   | 회원탈퇴 폼 페이지로 이동                               |
| 5     | 회원탈퇴 처리          | POST        | `/register/deleteuser` | `id`, `name`, `pwd`                                                 | 사용자 정보를 확인 후 회원 탈퇴 처리                    |

---
<br>
<br>
<br>


---
### Payment

| Index | 기능 | Http Method | 요청 URL | Request  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
|0| 결제|Request|`/verify/{imp_uid}`| `imp_uid` | 가맹점 ID를 받고 결제 및 검증요청|
|1|포인트 결제 기록 저장|POST|`/savePayment`|`Payment`|포인트 결제 기록 저장|
|2|삼정 구매 결제 기록 저장|POST|`/orderPayment`|`orderProductDTO`|주문번호에 따른 상품들|
|3|결제 취소|POST|`/cancel`|`{"impUid":"아임포트아이디","merchantUid":"상점아이디","cancelAmount":"취소 가격","reason":"사유","usePoint":사용된포인트}`||
|4|포인트내역|GET|`/getMyPaymentsData`|`{"categoryId" :?}`| 충천내역,사용내역 ,지급내역|
|5|상품 구매내역|GET|`/myOrder`||상품 구매 ,취소내역|
---
<br>
<br>
<br>

---
### Chat

### **Base Path:** `/ws`

| Index | 기능 | Http Method | 요청 URL | Request  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
|0|||``|||
---
<br>
<br>
<br>

---

### Admin 

### **Base Path:** `/admin`

| Index | 기능 | Http Method | 요청 URL | Request  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
|0|||``|||
---
<br>
<br>
<br>

---
### Trainer

### **Base Path:** `/trainer`

| Index | 기능 | Http Method | 요청 URL | Request  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
|0|||``|||


### **Base Path:** `/consultation`

| Index | 기능 | Http Method | 요청 URL | Request  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
|0|||``|||

---
<br>
<br>
<br>

---
### CHALLENGE

### **Base Path:** `/challenge`

| Index | 기능 | Http Method | 요청 URL | reques  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
| 0     | 챌린지 목록    | GET         |   ""      | `{   title: "챌린지",date: "2024-01-01"}` | - 유저가 속한 챌린지 목록 <br> - 카테고리별 챌린지 목록 <br> - 상위 top3 챌린지            |
| 1     | 챌린지 검색        | GET        |     /search   |                   |     |
| 2     | 챌린지 작성    | POST      | /{id}   | `{ title: "업데이트된 챌린지" }`  | |
| 3     | 챌린지 상세 조회  | GET       | /{id}   |    |   |
| 4     | 챌린지 참여하기   | GET         | /{id}   |    |   |
|||||||

### **Base Path:** `/chellComment`
### **Base Path:** `/proofComment`
### **Base Path:** `/proofShot`

---
<br>
<br>
<br>

---

### QnA

### **Base Path:** `/qna`

| Index | 기능 | Http Method | 요청 URL | reques  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
| 0     | 질문 목록    | GET         |   ""      |  |질문 리스트 |
| 1     | 질문 작성        | GET        |     /add|                   |     |
| 2     | 질문 추가        | POST        |    /add|                   |     |
| 3     | 질문 상세    | POST      | /detail   |   | |
| 4     | 질문에 답변  | GET       | /comment   |    |   |
|||||||

---
<br>
<br>
<br>

---
### 운동추천

### **Base Path:** `""`

| Index | 기능 | Http Method | 요청 URL | reques  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
| 0     | 맞춤운동 찾기    | GET     |/findME|      |맞춤운동 찾기 질문 |
| 1     | 결과창        | GET        |/findResult|      |맞춤운동 결과 표시 |
| 2     | 운동상세정보        | GET |    /exerciseDetail|                 |  운동설명   |
|||||||
---
<br>
<br>
<br>

---
### 상점

### **Base Path:** `/shop`

| Index | 기능 | Http Method | 요청 URL | reques  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
| 0     | 상점리스트    | GET     |/findME|      |맞춤운동 찾기 질문 |
| 1     |  상품상세정보 | GET        |//shopDetail/{prid}|   prid   |상품 번호를 가져와서 표시 |
| 2     | 상품삭제        | DELETE |    /delete/{prid}|      prid   |  상품 번호를 가져와서 삭제 |
| 3     | 상품추가        | GET |    /addProduct|                 |  관리자만 사용가능 |
| 4     | 상품추가        | POST |    /add|                 |  관리자만 사용가능 |
| 5     | 장바구니에 상품 추가   | POST |    /cart/add|                 |   |
|||||||
---
<br>
<br>
<br>

---
### 장바구니

### **Base Path:** `/cart`

| Index | 기능 | Http Method | 요청 URL | reques  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
| 0     | 장바구니 목록    | GET     |""|      | |
| 1     | 장바구니 상품개수 수정        | POST |/update|      | |
| 2     | 장바구니 상품 삭제        | POST |    /delete|                 |    |
|||||||
---
<br>
<br>
<br>

---


