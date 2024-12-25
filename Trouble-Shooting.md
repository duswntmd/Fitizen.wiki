<br>
<br>
<br>
<br>

---

# 🔧 **파이썬 서버와 스프링 서버 연동 시 422 에러 해결 과정**

### 상황 (Situation)
```python
422 Unprocessable Entity : 이 응답은 서버가 요청을 이해하고 요청 문법도 올바르지만, 요청된 지시를 따를 수 없음을 나타냄.
```
### 원인 (Reason)
> 가설: json 형식에서  ' '  대신 "" 
> 타입 불일치 :요청된 데이터의 타입이 서버에서 기대하는 타입과 맞지 않음
> 병합 과정에서 버전 불일치
** 위의 원인들 중 어느 것도 해당되지 않았다 **

<br>

> 파이썬 코드 병합 과정에서 코드가 길어져 가독성이 떨어졌고, 이를 해결하기 위해 함수를 외부에 두고 불러오는 방식으로 모듈화하려고 시도했던점
> 하지만, 모듈화는 코드 재사용을 위한 접근 방식이었으며, 이 방식 자체가 잘못된 접근이었음을 알게 되었다. 파이썬 코드를 재사용을 하지 않는다는점

### 해결 (Solution)

> chatFunction.py 를 외부에서 불러오지 말고  함수들을 AI 서버코드내에 선언하였다. 

<sub>작성자: 정재호, 연주승</sub>

---

<br>
<br>
<br>
<br>

---
# 🔧스프링 시큐리티 이슈 

### 상황 (Situation)
- 시큐리티 적용했는데... 분명 인증 권한 설정도 맞다. 근데 .jsp페이지가 화면에 보이지 않는 오류가 발생했다.

### 원인 (Reason)
> 스프링 시큐리티 6.0부터 forward 방식으로 페이지 이동할 때 인증이 기본으로 걸리도록 변경되었습니다.
> 기존에는 DispatcherType.FORWARD 방식으로 페이지가 이동할 때 인증을 우회할 수 있었으나, 최신 버전에서는 이 방식에도 인증이 요구됩니다.
  
> antMatcher의 ignore 방식을 권장하지 않게 되었습니다. 이제는 RequestMatcher를 사용하여 인증이 걸리지 않도록 해야 합니다.

### 해결 (Solution)
> 문제를 해결하려면 포워딩된 요청에 대해 인증 없이 모든 사용자에게 접근을 허용하도록 설정해야 합니다.
```java
.dispatcherTypeMatchers(DispatcherType.FORWARD, DispatcherType.ERROR).permitAll()
```

<sub>작성자: 정재호, 연주승</sub>

---

<br>
<br>
<br>
<br>

---
# 🔧 AWS 배포 전 .JAR 파일 만드는 과정에서 오류 발생 

### 상황 (Situation)
- CMD 오류:  cannot find simbol error , get~() set~() 등등 
- 인텔리제이로 .JAR파일 생성시 dataSource 오류 (jdk 오류인줄 알았지만 해결하지 못함,특정 페이지만 로드되고 다른 페이지는 못찾고 있다...)
-  Main-class : fitizenAplication
   정보있는 .txt파일 생성후 .jar 파일 생성시 오류  class 못찾음

### 원인 (Reason)

- 특정 페이지가 안보였던 건 .jsp 페이지 였다. 해결하기위해 .jar대신 .war 파일로 생성하여 오류를 해결했다.
- cannot find simbol error 은 웹소캣 테스트 과정에서 문제가 생겼다 

### 해결 (Solution)

> mvn clean install -DskipTests

```java
<packaging>war</packaging> <!-- WAR로 설정 -->
```

<sub>작성자: 정재호</sub>

---

<br>
<br>
<br>
<br>

---
# 🔧채팅 메세지 백업 시 메세지가 중복으로 발생하는 오류 

### 상황 (Situation)
- 로컬 환경에서 다른 세션 2개(2명)이 채팅후 소캣 재 연결 시 메세지가 2개씩 저장되는 현상.
가설 1: 백업 및 메세지 저장 요청이 2번 되는가 <br>
가설 2: 동일한 세션이 중복 되는가
### 원인 (Reason)

```java

        // 동일한 roomId에 있는 사용자들에게만 메시지 전송
        if (StringUtils.hasText(roomId) && roomMap.containsKey(roomId)) {
            for (WebSocketSession ss : roomMap.get(roomId).values()) {
                if (ss.isOpen()) {  // 세션이 열려 있는지 확인
                    ss.sendMessage(message);

                    data.setSenderId(user.getId());
                    data.setRoomId(Integer.parseInt(roomId));
                    data.setMessage(msg != null ? msg : "");
                    data.setImg(img != null ?  originImgName: "");
                    data.setUImg(img != null ? UUIDImgName: "");
                    data.setSentAt(LocalDateTime.now());

                    // 알림 서비스 도입
                    List<String> users =pService.getUserIdsByChallengeId(Integer.parseInt(roomId));
                    chatService.saveChallMessage(data,users);
                    // 각 사용자에게 알림 소켓으로 읽지 않은 메시지 개수 전송
                    for (String id : users) {
                        if (!id.equals(user.getId())) {
                            alarmHandler.notifyUnreadCountsToUser(id);
                        }
                    }

                }
            }
        }

```
> 같은 방 사용자에게 메세지를 전달하는 for문에 저장로직을 넣었음... 즉 인원수에 비례하여 자장이 n번됨.. 

### 해결 (Solution)
```java

        // 동일한 roomId에 있는 사용자들에게만 메시지 전송
        if (StringUtils.hasText(roomId) && roomMap.containsKey(roomId))
        {
            for (WebSocketSession ss : roomMap.get(roomId).values())
            {
                if (ss.isOpen())
                {  // 세션이 열려 있는지 확인
                    ss.sendMessage(message);  // 메시지 전송
                }
            }
            // 메시지 저장 (한 번만 실행)
            data.setSenderId(user.getId());
            data.setRoomId(Integer.parseInt(roomId));
            data.setMessage(msg != null ? msg : "");
            data.setImg(img != null ? originImgName : "");
            data.setUImg(img != null ? UUIDImgName : "");
            data.setSentAt(LocalDateTime.now());

            // 알림 서비스 도입 및 메시지 저장
            List<String> users = pService.getUserIdsByChallengeId(Integer.parseInt(roomId));
            chatService.saveChallMessage(data, users);

            // 각 사용자에게 알림 소켓으로 읽지 않은 메시지 개수 전송
            for (String id : users) {
                if (!id.equals(user.getId())) {
                    alarmHandler.notifyUnreadCountsToUser(id);
                }
            }
        }

```
> 로컬에서는 문제 없었던 이유는....말안해도 알것이다..

> 로컬환경에서만 테스트하게 되면 웹소캣 같은 양방향 통신시 주의해야하며 테스트를 꼭 진행해야 한다.

<sub>작성자: 정재호</sub>

---

<br>
<br>
<br>
<br>

---

# 🔧트레이너 이미지 2개 저장 시 조건문 에러 

### 상황 (Situation)
- 트레이너 상세정보에서 트레이너가 프로필 이미지 , 배경이미지를 등록하는 과정에서 2개 변경, 2개중 1개 변경,  2개를 기존 이미지로 적용시 xml 에서 조건문이 필요하다
- <if test ~     오류가 발생한다 

### 원인 (Reason)

- 코드에는 문제가 없었다...

### 해결 (Solution)
> NVL 함수로 변경하요 로직 간편화. 자바 null ,오라클 null 다름. 자바에서"" 처리함 오라클 빈 문자열 = "" 은 NULL활용하였음

```xml

  <update id="updateInfo" parameterType="com.sku.fitizen.domain.Trainer.Trainer">
        UPDATE TRAINERS
        SET
            WORKPLACENAME = #{workPlaceName},
            LOCATION = #{location},
            WORKYEARS = #{workYears},
            INTRODUCTION = #{introduction},
            PROFILE_IMAGE = NVL(#{profileImage}, PROFILE_IMAGE),
            BACKGROUND_IMAGE = NVL(#{backGroundImage}, BACKGROUND_IMAGE)

        WHERE USERID = #{userId}
    </update>
```

<sub>작성자: 정재호</sub>

---

<br>
<br>
<br>
<br>

---

# 🔧챌린지 삭제 시... 기존 데이터들은?

### 상황 (Situation)
```
챌린지 id(pk)    - 참여자 테이블 -  참여자 채팅 메세지 - 메세지 알림 

                 

                -  챌린지 인증 게시판 - 인증 게시판 댓글   - 인증테이블
```
> 챌린지 아이디로 챌린지 참여자들끼리 채팅과 인증 게시판을 이용한다 . 챌린지 시작전(모집 단계에서는) 삭제가 가능하게 하고 싶다 
> 삭제 로직 작성시 자식부터 삭제하는 transaction을 작성 할 것인가 ,CASCADE 로 할것인가 

### 해결 (Solution)
> CASCADE 로 설정함 

<sub>작성자: 정재호</sub>

---

<br>
<br>
<br>
<br>

---

# 🔧Kakao map API 동작 오류 

### 상황 (Situation)
- localhost 환경에서는 정상 동작하였지만 ip주소(다른 컴퓨터)로 들어갈 시 동작하지 않았다  

### 원인 (Reason)

> https 환경이 갖춰줘야 한다 

![스크린샷 2024-11-25 112106](https://github.com/user-attachments/assets/79e53c5b-64c2-48e3-aa0c-c3bf8a77fe31)
> 사설 https keystore.p12를 Spring Boot에 적용 kakaoMap이 정상 동작 하였으나 FastApi SSL오류 발생 


### 해결 (Solution)
> https가 없으면 평문으로 데이터가 움직이는데 중간에 가로채면 취약하기에 사용해야함 오류를 고치기위히 임시https 허가증을 체인하여 암호화해 가짜인증을 발급
> CA인증서인 일부 https를 인증해주는 기관에서 사용해야 적용됨
> AWS배포과정에서  Nginx https로 해결해야만 함 

<sub>작성자: 연주승</sub>


---

<br>
<br>
<br>
<br>

---

# 🔧 **자세 분석 AI 개발 해결과정**

### **상황 (Situation)**
- 이더넷 IP를 확인한 후 C 클래스 IP 대역을 사용하는 것을 확인했다.
- `ping`을 통해 내부 컴퓨터 간의 통신이 가능함을 확인했다.
- 개발은 노트북과 데스크톱을 이용하여, Spring Boot 서버와 AI 서버를 나누어 사용했다.
- AI를 실행하는 중에 GPU 부족 문제로 RTX 3060으로 대체하여 실행했다 (vRAM이 중요한 요소).

### **원인 (Reason)**
1. **Spring Boot와 FastAPI 간의 통신 문제**
   - FastAPI 서버와 Spring Boot 서버 간의 데이터가 제대로 전달되지 않는 문제가 발생했다.
   - FastAPI에서 HTTP 버전이 1.1로 설정되어 있음을 확인하고, 이를 Spring Boot와 호환되도록 수정했다.
   
2. **동영상 전송 문제**
   - Spring Boot에서 분석한 동영상이 FastAPI 서버로 전송되지 않았다.
   - 동영상이 FastAPI 서버에서 제대로 저장되고, URL을 통해 접근할 수 있는지 확인한 후 문제를 파악했다.
   
### **해결 (Solution)**

1. **FastAPI와 Spring Boot 간의 통신 문제 해결**
    - FastAPI에서 HTTP 1.1을 사용하고 있었는데, 이를 Spring Boot 서버와 호환되도록 `.version(HttpClient.Version.HTTP_1_1)`을 설정하여 해결했다.
   
    ```java
    HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(pythonServerUrl + "analyzevideo"))
                    .header("Content-Type", "application/json")
                    .version(HttpClient.Version.HTTP_1_1)
                    .POST(HttpRequest.BodyPublishers.ofString(json))
                    .build();
    ```

2. **동영상 전송 문제 해결**
    - FastAPI 서버에서 동영상을 Spring Boot로 전송하려고 했으나 전송이 되지 않았다.
    - 이를 해결하기 위해 다음과 같은 사항들을 점검했다:
      1. **FastAPI 서버에서 동영상 파일이 제대로 저장되지 않았는지 확인**: 파일 탐색기를 통해 동영상이 실제로 저장되어 있는지 확인.
      2. **FastAPI 서버에서 동영상이 URL로 정상적으로 보여지는지 확인**: 동영상이 정상적으로 실행되고 있는지 테스트.
      3. **FastAPI 서버에서 Spring Boot로의 URL을 통한 동영상 전송이 정상적으로 이루어지는지 확인**.

    - 동영상 인코딩 문제로 인해 Spring Boot로 전송되지 않음을 확인했다.
    - 동영상 인코딩을 OpenCV에서 사용하는 H264 포맷으로 변환한 후 전송을 시도했다.
    - 구글에서 동영상 인코딩 변환기를 사용하여 H264 포맷으로 변환하고, Spring Boot에 성공적으로 전송했다.

    ```python
    fourcc = cv2.VideoWriter_fourcc(*'H264')  # H264로 인코딩 설정
    ```

3. **H264 모델 버전 불일치 문제 해결**
    - H264 모델 버전 불일치로 인해 서버에서 요청에 대한 응답이 없었다.
    - 이를 해결하기 위해 H264 모델을 올바른 버전으로 다운로드한 후 다시 시도하여 동영상 전송이 성공적으로 완료되었다.

<sub>작성자 : 연주승</sub>

---

<br>
<br>
<br>
<br>

---

# 블렌더 사용법

<img width="600" height="400" alt="mp4_flip_03" src="https://github.com/user-attachments/assets/82fc7d91-7a92-4b9a-b5d9-0ffa2803cf83">

### 기본 설정
- **해상도**: x 640px, y 480px  
- **프레임**: 30fps  
- **출력 위치**: 기본 위치는 `/tmp`에 저장되며, 필요시 저장소 위치 변경 가능  
- **파일 형식 및 인코딩**: MPEG 비디오 및 MPEG-4  

### 작업 순서
1. **File → New → Video Editing**  
2. **저장하지 않음** (필요시 저장)
3. **Add → Movie**  
   - **Desktop**에서 영상 선택 후 추가
   - **Movie Script 추가**
4. **Frame Range**: 필요한 영상 길이에 맞춰 설정 (예: 1 ~ N까지)

### 영상 편집
- **좌우 반전**:
  1. **Transform** 클릭
  2. **Mirror X Axis** 클릭
  3. 영상이 좌우 반전됨

### 출력
1. **Render** → **Render Animation**  
   - 지정한 저장소에 저장됨

<sub>작성자 : 연주승</sub>

---

<br>
<br>
<br>
<br>

---

# 🔧 **JSP에서 권한 확인 문제 해결 과정**

### **상황 (Situation)**
- Thymeleaf를 사용할 때는 HTML에 조건문을 한 줄만 넣어주면 로그인한 사용자의 Role을 쉽게 확인할 수 있었다.
- 하지만 JSP에서 같은 방식으로 조건문을 작성했을 때, Role을 제대로 받아오지 못하고 페이지가 에러가 발생하거나 null 값이 나오는 문제가 발생했다.

### **원인 (Reason)**

```
<!--잘못 사용한 코드1, 세션에 저장된 role이 admin과 같으면 보이게하기 -->
<c:if test="${sessionScope.role eq 'admin'}">
        <a href="shop/addProduct">상품 추가하기</a>
    </c:if>
```
```
<!--잘못 사용한 코드2, 시큐리티에서 권한 확인, taglib필요함(근데 넣어도 안됨(?))-->
<div sec:authorize="hasRole('ROLE_ADMIN')">
        <a href="/shop/addProduct">상품 추가하기</a>
    </div>
```

1. **JSP에서 Role을 세션에서 제대로 가져오지 못함**
   - Thymeleaf에서는 `#authorization.expression('!hasRole(''ROLE_ADMIN'')')`을 사용하여 Role을 확인하는 방식이 가능했으나, JSP에서는 이를 직접 세션에서 가져와야 했기 때문에 권한 정보를 제대로 받아오지 못했다.
   
2. **Spring Security Taglib를 사용할 때 발생하는 문제**
   - `sec:authorize` 태그를 사용하려 했지만, Spring Security의 설정이 JSP에서 제대로 작동하지 않아 Role 정보를 가져오지 못하고 페이지 에러가 발생했다.

### **해결 (Solution)**

1. **Controller에서 Role 확인 후 Model에 저장**
   > Authentication 객체를 사용하여 로그인한 사용자의 권한을 확인하고, `ROLE_ADMIN` 권한이 있을 경우 해당 정보를 `model`에 저장하여 JSP로 전달했다.
   
```java
   @GetMapping("")
   public String list(Authentication authentication, Model model, HttpSession session) {
       if (authentication != null) {
           // 사용자 권한 리스트 가져오기
           for (GrantedAuthority authority : authentication.getAuthorities()) {
               if (authority.getAuthority().equals("ROLE_ADMIN")) {
                   model.addAttribute("userRole", "ROLE_ADMIN");
                   break;
               }
           }
       }
       String userId = (String) session.getAttribute("userId");
       model.addAttribute("list", shopService.getAllProducts());
       return "shopList";
   }
```

2. JSP에서 Role 확인

```java

<c:if test="${userRole == 'ROLE_ADMIN'}">
    <a href="shop/addProduct">상품 추가하기</a>
</c:if>

```
<sub>작성자 : 박성재</sub>

---