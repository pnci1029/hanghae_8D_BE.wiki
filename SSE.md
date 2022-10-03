# 기술적 의사결정
*현재 기획한 서비스의 알림 기능은 단순한 단방향 통신을 구현하여 리소스에 대한 자원을 낭비하지 않는게 효율적이라고 판단하여 Web socket과 SSE 중 서버측에서 데이터를 보내주는 형식의 SSE 기술을 도입하였다.
- HTTP / 1.1 경우 6개의 Connection만 지원
- IE/ edge 접속시 프론트 측에서 EventPolyFill 라이브러리를 사용해야함

# 기술적 대안
* Websocket, SSE, WebFlux

# 도입 이후 이슈 사항
1. 비동기 처리 이슈
- 댓글이 달리면 댓글이 달리는 처리 과정이 완료되어야 알림이 발송되는 문제가 발견되었고 속도가 600ms까지 느려지는 상황까지 발생
- 메일 기능까지 추가했을 때 심지어 1000ms까지 치솓는 상황 발생
1. 테이블 생성시 column에 @Embedded 어노테이션 활용하여 content, url 클래스를 생성하였는데 비동기 처리가 적용되지 않음
2. 서버 배포 후 로그인한 유저가 subscribe도 안되고 실시간 알림 기능이 구현되지 않는 상황 발생


# 해결과정
1. @Async 어노테이션 활용해서 비동기 처리
- 댓글이 달림과 동시에 알림과 메일이 발송되어야하기 때문에 mail, notification service단에 비동기처리를 해주었음
<img src= "https://user-images.githubusercontent.com/107388110/193526574-0e801b2f-1b13-4332-bd55-bb837345613b.PNG">
<img src= "https://user-images.githubusercontent.com/107388110/193526594-55bae257-dd2f-42cf-bf02-368c5809245c.PNG">

2.  Notification table에 Embedded를 사용하지 않고 직접 column을 주입하는 방법으로 변경

- 하지만 1번째 알림과 메일이 발송되고 2번째 알림과 메일은 계속해서 proxy & nullpoint 등의 에러가 발생함
- ThreadPoolExecutor 활용하여 쓰레드풀을 커스텀하여 생성하여 해결
<img src= "https://user-images.githubusercontent.com/107388110/193526612-149ddd5f-131d-49f2-8987-b974f55369d0.PNG">

3. 요청에 대한 응답속도가 느리거나 단방향 통신 속도의 문제라고 생각하여 해당 reference를 확인하던 중 접근 방식에 대한 문제가 Nginx 프록시 서버쪽에 있다고 생각하고 접근함
- HTTP/1.1 을 프록시에 사용할 수 없는 경우에는 요청값에 관계없이 본문이 버퍼링 될 수 있다는 사실을 확인 → proxy_buffering off 옵션을 추가함

<img src= "https://user-images.githubusercontent.com/107388110/193526622-ed17c39a-d53e-43b4-96fd-f4e190d5f09e.PNG">