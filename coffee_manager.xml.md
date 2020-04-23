이 파일은 [[coffee_manager.exe]] 가 실행 될때 필요한 설정값을 저장 하고 있다.


 형식은 아래와 같다.

``` xml
<?xml version="1.0" encoding="utf-8"?>

<!--
  cofee manager initial setting file
-->

<!--
using  in version 1.0

-->
<coffee_manager
  version ="1.0"
  date="11122019">

  <log enable="true">
    the setting data of logging system.
  </log>

  <tls enable="true">
    default is true. "ture" use wss, "false" use ws protocol. 
  </tls>

  <server port="443">
    on wss, default server port is 443. on ws, 80
  </server>
  
</coffee_manager>
```
 

log element 의 enable attribute 는 true 또는 false 값으로 설정 할 수 있고, true 이면 [[coffee_manager.exe]]가 실행 중에 로그 파일을 생성한다. 기본값은 true 이다.

tls element 의 enable attribute 는 true 또는 false 값으로 설정 할 수 있고, true 이면 [[coffee_manager.exe]]가 TLS 즉 WSS( 보안웹소켓 ) 프로토콜을 사용하고, false 이면, WS( 웹소켓 ) 프로토콜을 시용한다. 기본값은 true 이다. 이 값이 변경되도 적용하기 위해서는 [[coffee_manager.exe]]를 재시작 해야 한다.

server element 의 port attribute 는 서버에서 사용하는 포트 번호를 나타낸다.

이 attribute 값의 정의가 없으면, wss 프로토콜 모드에서는 443 포트를, ws 프로토콜 모드에서는 80 포트를 사용한다.
