# API 명세서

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

### Q&A

### **Base Path:** `/qna`

| Index | 기능 | Http Method | 요청 URL | reques  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
| 0     | 질문 목록    | GET         |   ""      |  |질문 리스트 |
| 1     | 질문 작성        | GET        |     /add|                   |     |
| 2     | 질문 추가        | POST        |    /add|                   |     |
| 3     | 질문 상세    | POST      | /detail   |   | |
| 4     | 질문에 답변  | GET       | /comment   |    |   |
|||||||

### 운동추천

### **Base Path:** `""`

| Index | 기능 | Http Method | 요청 URL | reques  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
| 0     | 맞춤운동 찾기    | GET     |/findME|      |맞춤운동 찾기 질문 |
| 1     | 결과창        | GET        |/findResult|      |맞춤운동 결과 표시 |
| 2     | 운동상세정보        | GET |    /exerciseDetail|                 |  운동설명   |
|||||||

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

### 장바구니

### **Base Path:** `/cart`

| Index | 기능 | Http Method | 요청 URL | reques  | Description|
|:-----:|:----|:-----------:|---------|---------|------------|
| 0     | 장바구니 목록    | GET     |""|      | |
| 1     | 장바구니 상품개수 수정        | POST |/update|      | |
| 2     | 장바구니 상품 삭제        | POST |    /delete|                 |    |
|||||||