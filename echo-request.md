이 request 는 클라이언트에서 수신한 데이타를 그대로 클라이언트에게 송신한다.

테스트 용도나 내부적으로 클라이언트가 서버에 처음 연결해서 session 값을 받을 때 사용한다.

이 request 에 사용되는 데이타  이름과 값은 다음과 같다.
  * **클라이언트 송신**
    - request_type : string 타입, 전송 방향.
      * "T" : 클라이언트에서 서버로 전송.
    - session_number: 숫자 타입, 서버와 클라이언트 간에 형성된 session 번호.
      * 16진수로 표현 했을때, 0xFFFFFFFF 가 아닌 양의 정수.
    - packet_owner : string 타입, 현재 요청이 coffee manager 용인지, 각 장비용인지 구분.
      * "M" : coffee manager 용.
    - device_index : 숫자 타입, 각 장비용일 경우, coffee manager에서 관리하는 해당 장비의 인덱스 값.
      * 0 : 이 request는 장비와 상관 없으므로 "0".
    - action_code : string 타입, 실행 할 요청.
      * "E" :  echo request 라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0
     - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : data_field 값은 string.
    - data_field : string 로 
      * 임의의 문자열

  * **클라이언트 수신**
    - request_type : string 타입, 전송 방향.
      * "R" : 서버에서 클라이언트로 전송.
    - session_number: 숫자 타입, 서버와 클라이언트 간에 형성된 session 번호.
      * 16진수로 표현 했을때, 0xFFFFFFFF 가 아닌 양의 정수.
    - packet_owner : string 타입, 현재 요청이 coffee manager 용인지, 각 장비용인지 구분.
      * "M" : coffee manager 용.
    - device_index : 숫자 타입, 각 장비용일 경우, coffee manager에서 관리하는 해당 장비의 인덱스 값.
      * 0 : 이 request는 장비와 상관 없으므로 "0".
    - action_code : string 타입, 실행 할 요청.
      * "E" :  echo request 라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0
     - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : data_field 값은 string.
    - data_field : string  array 로 
      * 클라이언트가 송신한 데이타가 hex string 타입이면 hex string으로 수신.
      * 클라이언트가 송신한 데이타가 string 이면, 하나의 요소를 갖는 string 배열로 수신.

