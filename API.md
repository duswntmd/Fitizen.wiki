# API 명세서

## 목차
***

1. [BOARD](#BOARD)
2. [KAKAO MAP](#KAKAO-MAP)
3. [LOGIN](#LOGIN)
4. [REGISTER](#REGISTER)
5. [Payment](#Payment)
6. [Chat](#Chat)
7. [Admin](#Admin)
8. [Trainer](#Trainer)
9. [CHALLENGE](#CHALLENGE)
10. [QnA](#QnA)
11. [운동추천](#운동추천)
12. [상점](#상점)
13. [장바구니](#장바구니)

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

| Index | 기능 | Http Method | 요청 URL | Request | Description |
|:-----:|:----|:-----------:|---------|---------|------------|
| 1 | 내 상담 목록 조회 | GET | `/ws/myConsultation` | - | 사용자의 상담 목록을 조회하고, 트레이너 여부에 따라 다르게 데이터 반환 |
| 2 | 내 챌린지 목록 조회 | GET | `/ws/myChallenges` | - | 사용자의 챌린지 목록을 조회 |
| 3 | 챌린지 참여자 목록 조회 | GET | `/ws/challUsers/{roomId}` | `roomId` | 특정 챌린지에 참여한 유저 목록을 조회 |
| 4 | 메세지 읽음 처리 | POST | `/ws/readMessage` | `messageId` | 특정 메세지를 읽음 처리 |
| 5 | 상담 메세지 읽음 처리 | POST | `/ws/readMessageConsult` | `messageId` | 상담 메세지를 읽음 처리 |
| 6 | 안읽은 메세지 수 조회 | GET | `/ws/unreadMessageCount` | - | 사용자의 안 읽은 메세지 수를 조회 |
| 7 | 채팅 페이지 이동 (챌린지) | GET | `/ws/in` | `roomId` | 사용자가 참여하는 챌린지의 채팅 페이지로 이동 |
| 8 | 채팅 페이지 이동 (상담) | GET | `/ws/tin` | `consultId` | 트레이너가 참여하는 상담의 채팅 페이지로 이동 |
---
<br>
<br>
<br>

---

### Admin 

### **Base Path:** `/admin`

| Index | 기능 | Http Method | 요청 URL | Request | Description |
|:-----:|:----|:-----------:|---------|---------|------------|
| 1 | 트레이너 목록 조회 | GET | `/admin/getTrainers` | - | 승인되지 않은 트레이너와 승인된 트레이너 목록을 조회 |
| 2 | 트레이너 승인 | GET | `/admin/approveTrainer/{trainerNo}` | `trainerNo` | 특정 트레이너를 승인 처리 |
| 3 | 사용자 목록 조회 | GET | `/admin/getUsers` | - | 관리자용 사용자 목록 조회 |

---
<br>
<br>
<br>

---
### Trainer

### **Base Path:** `/trainer`

| Index | 기능 | Http Method | 요청 URL | Request | Description |
|:-----:|:----|:-----------:|---------|---------|------------|
| 1 | 트레이너 목록 조회 | GET | `/trainer` | - | 승인된 트레이너 목록을 조회 |
| 2 | 트레이너 검색 | GET | `/trainer/search` | `info` | 주어진 조건에 맞는 트레이너 목록을 검색 |
| 3 | 트레이너 상세 정보 조회 | GET | `/trainer/detail/{trainerNo}` | `trainerNo` | 특정 트레이너의 상세 정보를 조회 |
| 4 | 트레이너 정보 페이지 이동 | GET | `/trainer/InfoPage` | - | 트레이너의 개인 정보를 조회하는 페이지로 이동 |
| 5 | 트레이너 정보 업데이트 | POST | `/trainer/updateInfo` | `Trainer info`, `profilePhoto`, `workPlacePhoto` | 트레이너 정보를 업데이트 |



### **Base Path:** `/consultation`


| Index | 기능 | Http Method | 요청 URL | Request | Description |
|:-----:|:----|:-----------:|---------|---------|------------|
| 1 | 트레이너 상담신청 | GET | `/consultation/{trainerNo}` | `trainerNo` | 일반 유저가 트레이너에게 상담을 신청 |
| 2 | 상담 목록 조회 (내 상담 목록) | GET | `/consultation/myConsultation` | - | 트레이너와 일반 유저 각각의 상담 목록 조회 |
| 3 | 상담 취소 | GET | `/consultation/cancel/{trainerNo}` | `trainerNo` | 유저가 트레이너에게 신청한 상담을 취소 |
| 4 | 상담 승인 (트레이너) | GET | `/consultation/approve/{userId}` | `userId` | 트레이너가 유저의 상담을 승인 |
| 5 | 상담 거절 (트레이너) | GET | `/consultation/reject/{userId}` | `userId` | 트레이너가 유저의 상담을 거절 |
| 6 | 상담 재신청 | GET | `/consultation/reapply/{trainerNo}` | `trainerNo` | 유저가 상담을 재신청 |

---
<br>
<br>
<br>

---
### CHALLENGE

### **Base Path:** `/challenge`

| Index | 기능 | Http Method | 요청 URL | Request | Description |
|:-----:|:----|:-----------:|---------|---------|------------|
| 1 | 챌린지 목록 보기 | GET | `/challenge` | `categoryId` (카테고리 ID, 기본값 0) | 챌린지 목록을 카테고리별로 조회 |
| 2 | 챌린지 검색 | GET | `/challenge/search` | `info` (검색 조건) | 챌린지 검색 결과를 표시 |
| 3 | 챌린지 작성 폼 | GET | `/challenge/add` | - | 챌린지 작성 폼으로 이동 |
| 4 | 챌린지 등록 | POST | `/challenge/save` | `challenge` (챌린지 정보), `file` (첨부 파일) | 챌린지를 등록 |
| 5 | 챌린지 상세보기 | GET | `/challenge/detail/{id}` | `id` (챌린지 ID) | 챌린지 상세 정보를 표시 |
| 6 | 챌린지 참여 | GET | `/challenge/participate/{challengeId}` | `challengeId` (챌린지 ID) | 챌린지에 참여 |
| 7 | 포인트로 챌린지 참여 | POST | `/challenge/participate` | `spentPoint`, `challengeId` | 포인트를 사용하여 챌린지 참여 |
| 8 | 내가 참여한 챌린지 보기 | GET | `/challenge/myChall` | - | 내가 참여한 챌린지를 표시 |
| 9 | 챌린지 수정 | GET | `/challenge/edit` | - | 챌린지 수정 폼으로 이동 |
| 10 | 챌린지 삭제 | GET | `/challenge/delete/{challengeId}` | `challengeId` (챌린지 ID) | 내가 만든 챌린지를 삭제 |
| 11 | 챌린지 참여 취소 | GET | `/challenge/cancel/{challengeId}` | `challengeId` (챌린지 ID) | 내가 참여한 챌린지에서 취소 |

### **Base Path:** `/chellComment`
| Index | 기능 | Http Method | 요청 URL | Request | Description |
|:-----:|:----|:-----------:|---------|---------|------------|
| 1 | 댓글 작성 | POST | `/chellComment/addChallComment` | `challComment` (댓글 내용) | 로그인된 유저가 댓글을 작성 |
| 2 | 댓글 삭제 | GET | `/chellComment/deleteChallComment/{commentId}` | `commentId` (댓글 ID) | 유저가 본인의 댓글을 삭제 |
| 3 | 댓글 수정 | POST | `/chellComment/editChallComment` | `challComment` (수정된 댓글 내용) | 유저가 본인의 댓글을 수정 |

### **Base Path:** `/proofComment`
| Index | 기능 | Http Method | 요청 URL | Request | Description |
|:-----:|:----|:-----------:|---------|---------|------------|
| 1 | 사진 인증 게시판 댓글 작성 | POST | `/proofComment/addComment` | `proofComment` (댓글 내용) | 사진 인증 게시판에 댓글 작성 |
| 2 | 사진 인증 게시판 댓글 삭제 | GET | `/proofComment/deleteComment/{proofCommentId}` | `proofCommentId` (댓글 ID) | 사진 인증 게시판에서 댓글 삭제 |
| 3 | 사진 인증 게시판 댓글 수정 | POST | `/proofComment/editComment/{commentId}` | `proofComment` (수정된 댓글 내용) | 사진 인증 게시판에서 댓글 수정 |

### **Base Path:** `/proofShot`
| Index | 기능 | Http Method | 요청 URL | Request | Description |
|:-----:|:----|:-----------:|---------|---------|------------|
| 1 | 인증 사진 게시판 보기 | GET | `/proofShot/{id}` | `id` (챌린지 ID) | 인증 사진 게시판을 확인 (로그인 여부에 따라 게시판의 읽기/쓰기 여부 설정) |
| 2 | 인증 사진 작성 폼 | GET | `/proofShot/addProofShotForm/{id}` | `id` (챌린지 ID) | 인증 사진을 올리기 위한 폼 화면 표시 |
| 3 | 인증 사진 게시물 추가 | POST | `/proofShot/add` | `board` (인증 사진 게시물 내용), `file` (인증 사진 파일) | 인증 사진 게시물을 추가 |
| 4 | 채팅방에서 인증 게시물 올리기 | POST | `/proofShot/addChatProof` | `board` (인증 사진 게시물 내용), `base64Img` (base64로 인코딩된 이미지) | 채팅방에서 인증 사진 게시물을 올리기 |
| 5 | 인증 사진 인증 | POST | `/proofShot/verify` | `verify` (인증 정보) | 인증 사진을 검증하여 인증 처리 |
| 6 | 인증 사진 게시물 삭제 | GET | `/proofShot/deletePost/{proofNum}` | `proofNum` (인증 사진 게시물 번호) | 인증 사진 게시물을 삭제 |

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


