## 🔧자세 분석 AI 개발 해결과정
이더넷 IP를 확인후 C class를 사용하는 것을 확인했다
ping을 통하여 내부 컴퓨터끼리 통신이 가능한 것을 확인했다
개발은 노트북과 데스크톱을 이용하였고 Spring Boot서버와 Ai서버를 나누어 사용했다
Ai를 돌리던중 GPU부족으로 3060으로 대체하여 돌렸다 (vram중요) 

```
HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(pythonServerUrl + "analyzevideo"))
                    .header("Content-Type", "application/json")
                    .version(HttpClient.Version.HTTP_1_1)
                    .POST(HttpRequest.BodyPublishers.ofString(json))
                    .build();
```

Spring Boot와 FastApi간의 서로간의 통신에서 데이터가 안넘어가는 것을 확인했다
FastApi버전이 HTTP_1_1인 것을 확인 json요청으로 보내고 .version(HttpClient.Version.HTTP_1_1) 버전을 맞추어 해결하였다.

```
fourcc = cv2.VideoWriter_fourcc(*H264)
```
Spring Boot에서 동영상을 받은 후 분석한 영상을 넘기는 과정에서 영상이 안넘어 오는 현상을 확인
가설 
FastApi서버에서 URL로 영상이 Spring Boot로 안넘어 가는가? -> CRUL로 실제 데이터를 전송 200요청성공 O
FastApi서버에서 동영상이 저장이 안되어 있는가? -> 파일 탐색기를 통해서 영상의 유무확인 O
FastApi서버에서 URL을 통하여 동영상이 보여지는가? -> 동영상의 실행 확인 O
3가지를 확인 후 코드 재확인 
동영상을 이용하기 떄문에 OpenCv를 사용 그중 동영상 인코딩 문제로 인해서? -> 분석완료된 영상을 구글에서 동영상 인코딩 변환기로 H264 변경후 Spring boot에 전송 성공 
-> 인코딩 문제 확인 -> H264로 변경후 서버요청 미응답 이유: H264모델을 버전에 맞게 다운로드 -> 영상 넘기기 성공



# aws jupyternote book ai 서버 

```
버전 문제 ………………..

```

# aws 오류 보고 

```sql

1.cmd 오류 cannot find simbol error
get~() set~() 등등 해결못함 

2. 인텔리제이 project st~  빌드 방식 

java -jar <>.jar 오류 

dataSource 오류 
jdk 오류 인줄알았지만 해결 못함 

3.인텔리제이 우측 maven clean and packaging 오류 

특정 페이지만 로드되고 나머진 못찾음 

4. Main-class : fitizenAplication
   정보있는 .txt파일 생성후 .jar 파일 생성시 오류  class 못찾음


—————해결하면 적자. 

오류분석자 :  정재호
```

# 사설https
localhost에서 kakaoMap이 잘 동작하는 것을 확인 다른 컴퓨터로 들어갈 시 동작x -> 예상 https를 사용할 시 다른 컴퓨터에서 동작O


![스크린샷 2024-11-25 112106](https://github.com/user-attachments/assets/79e53c5b-64c2-48e3-aa0c-c3bf8a77fe31)


사설 https keystore.p12를 Spring Boot에 적용 kakaoMap동작확인 정상동작함 Spring securite에도 사용하겠다고 적용 -> 문제 발생 FastApi SSL오류 통신 불가
https가 없으면 평문으로 데이터가 움직이는데 중간에 가로채면 취약하기에 사용해야함 오류를 고치기위히 임시https 허가증을 체인하여 암호화해 가짜인증을 발급 ->
CA인증서인 일부 https를 인증해주는 기관에서 사용해야 적용됨 -> AWS올리면서 https로 해결 

# NVL 
```sql

트레이너 상세정보에서 트레이너 유저가 프로필 이미지 , 배경이미지를 등록한다 근데 둘중 하나만 하거나 둘다 원래 기존 이미지를 쓸거면 조건문이 필요하다
1. <if test ~     오류가 발생한다 코드상 문제는 없는데 왜 ..
2.NVL 로 바꿈 간결해짐     자바 null 오라클 null 다름 자바에서"" 처리함 오라클 빈 문자열 = "" 은 NULL활용 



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


#정말 큰일이다 
```sql
챌린지 id(pk)    - 참여자 테이블 -  참여자 채팅 메세지 - 메세지 알림 

                        -  챌린지 댓글  

                        -  챌린지 인증 게시판 - 인증 게시판 댓글   - 인증테이블


챌린지가 시작 되기전  즉 ,참가자를 모집중일때  작성자는 챌린지를 삭제 수정할 수 있게하고 기간이 시작되거나 종료되면 삭제,수정 불가능하고 기록을 남기고 싶다 .

1.CASCADE
2.﻿자식 부터  -> 부모 삭제  둘중하나를 써야한다 . 

2.방식 로직이 너무 많이 생기고 복잡해진다 
1. 기존 fk설정을 삭제하고 다시 해야한다 .......1을 도전한다.. bye ...
```




```sql
병합시 가장 많이 발생하는건 시퀸스 문제가 대다수.
이유 테스트 목적으로 임의로 데이터 삽입시 . 
SELECT 
    CONSTRAINT_NAME, 
    TABLE_NAME, 
    COLUMN_NAME
FROM 
    ALL_CONS_COLUMNS
WHERE 
    CONSTRAINT_NAME = 'SYS_C008331'; 제약 조건 오류 발생시  해당 제약 조건 검색 어떤 조건인지 확인 가능하여 오류 수정을 원활하게 가능하다.


SELECT TRAINER_SEQ.CURRVAL AS CURRVAL, TRAINER_SEQ.NEXTVAL AS NEXTVAL FROM DUAL; 시퀸스값 뽑기
```

# 프론트 엔드에서 

Spring Boot에서 URL 파라미터의 기본 처리 방식
무시되는 경우:

컨트롤러 메서드에 해당 파라미터가 없더라도 Spring은 이를 자동으로 무시합니다.
예: /user/myPage?activeTab=myChallengeList 요청이 들어와도 컨트롤러가 아래와 같은 형태라면 activeTab은 무시됩니다.

나중에 쓸거임

# 블랜더 사용법 
<img width="600" height="400" alt="mp4_flip_03" src="https://github.com/user-attachments/assets/82fc7d91-7a92-4b9a-b5d9-0ffa2803cf83">

- 해상도: x 640px, y 480px 
- 프레임: 30fps  
- 출력위치: 기본위치로 /tmp에 저장됨 필요시 저장소위치 변경
- 파일형식 및 인코딩: F mpeg video 및 mpeg-4 
- 파일 -> new -> viedo editing  -> 저장하지 않음(필요시 저장) -> 추가 -> movie -> desktop -> 영상선택 -> 무비 스크립트 추가  
  - > Frame Range 필요한 영상 길이에 맞춰서 사용 1 ~ N까지 
- 좌우 반전 하려면 TransForm 클릭 -> 미러 X축 클릭 -> 영상이 반전됨
- 출력: 좌측 상단 랜더 -> 애니메션을 랜더 -> 지정한 저장소에 저장됨

# 자세 분석 Ai 개발 해결과정
이더넷 IP를 확인후 C class를 사용하는 것을 확인했다
ping을 통하여 내부 컴퓨터끼리 통신이 가능한 것을 확인했다
개발은 노트북과 데스크톱을 이용하였고 Spring Boot서버와 Ai서버를 나누어 사용했다
Ai를 돌리던중 GPU부족으로 3060으로 대체하여 돌렸다 (vram중요) 

```
HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(pythonServerUrl + "analyzevideo"))
                    .header("Content-Type", "application/json")
                    .version(HttpClient.Version.HTTP_1_1)
                    .POST(HttpRequest.BodyPublishers.ofString(json))
                    .build();
```

Spring Boot와 FastApi간의 서로간의 통신에서 데이터가 안넘어가는 것을 확인했다
FastApi버전이 HTTP_1_1인 것을 확인 json요청으로 보내고 .version(HttpClient.Version.HTTP_1_1) 버전을 맞추어 해결하였다.

```
fourcc = cv2.VideoWriter_fourcc(*H264)
```
Spring Boot에서 동영상을 받은 후 분석한 영상을 넘기는 과정에서 영상이 안넘어 오는 현상을 확인
가설 
FastApi서버에서 URL로 영상이 Spring Boot로 안넘어 가는가? -> CRUL로 실제 데이터를 전송 200요청성공 O
FastApi서버에서 동영상이 저장이 안되어 있는가? -> 파일 탐색기를 통해서 영상의 유무확인 O
FastApi서버에서 URL을 통하여 동영상이 보여지는가? -> 동영상의 실행 확인 O
3가지를 확인 후 코드 재확인 
동영상을 이용하기 떄문에 OpenCv를 사용 그중 동영상 인코딩 문제로 인해서? -> 분석완료된 영상을 구글에서 동영상 인코딩 변환기로 H264 변경후 Spring boot에 전송 성공 
-> 인코딩 문제 확인 -> H264로 변경후 서버요청 미응답 이유: H264모델을 버전에 맞게 다운로드 -> 영상 넘기기 성공

# 챗봇 해결과정  적을 것 

# 파이썬서버 (FASTAPI)스프링 서버 연동시 422 에러 . 

## 422 Unprocessable Entity
- 이 응답은 서버가 요청을 이해하고 요청 문법도 올바르지만 요청된 지시를 따를 수 없음을 나타냄.
- '' 가 아닌 "" ,  타입 불일치 
- 병합 과정 버전 불일치 
- 어떤것도 해당 안됬다 . 
```python
from chat_functions import *

파이썬 코드 병합 과정에서 코드가 길어져  가독성이 떨어져 함수를 외부에 두고  불어오는 방식으로 사용했었음. 

하지만  저 방식은 모듈화 즉 코드 재 사용하기위함 .   접근 방식이 잘못됨 
-정재호 
```
``` 
연주승 :모듈화가 아닌, 챗봇 함수들을  최종 병합 코드에 넣고  실행함 

```




```python
언어모델은 어떤거? 
특화 챗봇은 어떻게? 파인튜닝 , RAG 서비스 

속도가 너무 느리다  어떻게 해결가능한가 파인튜닝으로 구현하면 빠른가
``` 



# 스프링 시큐리티
  가설1 -인증 권한 설정 문제 
  가설2 -jsp 문제 
  
해결 - 
```java
 .dispatcherTypeMatchers(DispatcherType.FORWARD, DispatcherType.ERROR).permitAll()
 포워딩된 요청에 대해 인증 없이 모든 사용자에게 접근을 허용


스프링 시큐리티 6.0부터 forward 방식 페이지 이동에도 default로 인증이 걸리도록 변경되었다고 한다.)
RequestMatcher를 사용하여 인가에 걸리지 않게 할 경로를 지정해주자(기억상 antMacher의 ignore를 사용하였었는데 권장하지 않는다고 한다.)

원인 분석 -주승 재호
```
# 스프링 시큐리티 이슈

## 상황 (Situation)
- **가설 1**: 인증 및 권한 설정 문제
- **가설 2**: JSP 관련 문제

## 원인 (Reason)
- 스프링 시큐리티 6.0부터 **forward 방식**으로 페이지 이동할 때 **인증**이 기본으로 걸리도록 변경되었습니다.
- 기존에는 **DispatcherType.FORWARD** 방식으로 페이지가 이동할 때 인증을 우회할 수 있었으나, 최신 버전에서는 이 방식에도 인증이 요구됩니다.
  
  **주승**과 **재호**가 원인을 분석한 결과, 기존의 `antMatcher`의 `ignore` 방식을 권장하지 않게 되었습니다. 이제는 `RequestMatcher`를 사용하여 인증이 걸리지 않도록 해야 합니다.

## 해결 (Solution)
문제를 해결하려면 **포워딩된 요청에 대해 인증 없이 모든 사용자에게 접근을 허용**하도록 설정해야 합니다.

```java
.dispatcherTypeMatchers(DispatcherType.FORWARD, DispatcherType.ERROR).permitAll()

```





# 채팅 알림 방식 :서버 폴링 vs 웹소캣 

# 채팅 : Ip 주소로 채팅 연결 채팅후
        메세지 백업시 중복 메세지 
        로컬 문제 없었음
       가설1 - 백업 및 메세지 저장 요청이 
              2번 되는가 

       가설2 - 동일한 세션이 중복 되는가
       
해결- 
```java
// 챌린지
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
같은 방 사용자에게 메세지를 전달하는 for문에 저장로직을 넣었음... 즉 인원수에 비례하여 자장이 n번됨.. 정말 멍청 그자체였다 .
```java
// 챌린지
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
로컬에서는 문제 없었던 이유는....말안해도 알것이다.. 
느낀점: 로컬환경에서만 테스트하게 되면 웹소캣 같은 양방향 통신시 주의해야하며 테스트를 꼭 진행해야한다.

# jsp에서 권한확인하기
thymeleaf 사용할때는 html에 조건문 한줄 넣어주면 됐는데 jsp에서 같은방식으로 하니 role을 받아오질 못한다

```
    <div th:if="${#authorization.expression('!hasRole(''ROLE_ADMIN'')')}">
    <p>관리자만 댓글을 추가할 수 있습니다</p>
</div>
```
위 html은 별도 설정 안해줘도  로그인한 사용자의 Role을 가져오는데
```
<!--잘못 사용한 코드1, 세션에 저장된 role이 admin과 같으면 보이게하기 -->
<c:if test="${sessionScope.role eq 'admin'}">
        <a href="shop/addProduct">상품 추가하기</a>
    </c:if>

<!--잘못 사용한 코드2, 시큐리티에서 권한 확인, taglib필요함(근데 넣어도 안됨(?))-->
<div sec:authorize="hasRole('ROLE_ADMIN')">
        <a href="/shop/addProduct">상품 추가하기</a>
    </div>
```
위 jsp코드는 role이 null이거나 아예 페이지 에러가나버린다.

해결한 코드

shopController.jsp
```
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
        model.addAttribute("list",shopService.getAllProducts());
        return "shopList";
    }
```

shopList.jsp
```

    <c:if test="${userRole == 'ROLE_ADMIN'}">
            <a href="shop/addProduct">상품 추가하기</a>
    </c:if>
```
컨트롤러에서 role확인한다음 admin이면 모델에 저장해서 jsp에 넘겨준다.(다른 사용자는 넘겨줄 필요가 없어서 안넘김)
