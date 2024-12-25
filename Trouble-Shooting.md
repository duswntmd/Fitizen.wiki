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

<sub>해결완료: 정재호, 연주승</sub>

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

<sub>해결완료: 정재호</sub>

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

<sub>해결완료: 정재호</sub>

---

<br>
<br>
<br>
<br>
---

# 사설https
localhost에서 kakaoMap이 잘 동작하는 것을 확인 다른 컴퓨터로 들어갈 시 동작x -> 예상 https를 사용할 시 다른 컴퓨터에서 동작O


![스크린샷 2024-11-25 112106](https://github.com/user-attachments/assets/79e53c5b-64c2-48e3-aa0c-c3bf8a77fe31)


사설 https keystore.p12를 Spring Boot에 적용 kakaoMap동작확인 정상동작함 Spring securite에도 사용하겠다고 적용 -> 문제 발생 FastApi SSL오류 통신 불가
https가 없으면 평문으로 데이터가 움직이는데 중간에 가로채면 취약하기에 사용해야함 오류를 고치기위히 임시https 허가증을 체인하여 암호화해 가짜인증을 발급 ->
CA인증서인 일부 https를 인증해주는 기관에서 사용해야 적용됨 -> AWS올리면서 https로 해결 


<br>
<br>
<br>
<br>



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

<sub>해결완료: 정재호</sub>

---

<br>
<br>
<br>
<br>


# 🔧챌린지 삭제 시... 기존 데이터들은?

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
---

<br>
<br>
<br>
<br>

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

---
