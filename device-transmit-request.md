이 request 는 서버에게 특정 장비로 특정 데이타를 송신하고, 응답을 수신 할 것을 요청한다.

이 request 는 장비의 프로토콜 상, 요청과 응답이 짝으로 이루어진 경우에만 사용한다.


이 request 에 사용되는 데이타  이름과 값은 다음과 같다.
  * **클라이언트 송신**
    - request_type : string 타입, 전송 방향.
      * "T" : 클라이언트에서 서버로 전송.
    - session_number: 숫자 타입, 서버와 클라이언트 간에 형성된 session 번호.
      * 16진수로 표현 했을때, 0xFFFFFFFF 가 아닌 양의 정수.
    - packet_owner : string 타입, 현재 요청이 coffee manager 용인지, 각 장비용인지 구분.
      * "D" : 디바이스 용.
    - device_index : 숫자 타입, 각 장비용일 경우, coffee manager에서 관리하는 해당 장비의 인덱스 값.
      * 0 이 아닌 양수 : 장비 인텍스 값.
    - action_code : string 타입, 실행 할 요청.
      * "t" : (소문자 알파벳 t 임) device transmit request  라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0~255 값
     - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0~255 값
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "H" : data_field 값은 16진수 형식의 string
    - data_field : string로 
      * 장비에게 보낼 데이타 : 예) 장비로 바이트 0, 바이트 1, 바이트 10을 보내고 싶으면, 이 값은 “00 01 0a” 가 된다.

  * **클라이언트 수신**
    - request_type : string 타입, 전송 방향.
      * "R" : 서버에서 클라이언트로 전송.
    - session_number: 숫자 타입, 서버와 클라이언트 간에 형성된 session 번호.
      * 16진수로 표현 했을때, 0xFFFFFFFF 가 아닌 양의 정수.
    - packet_owner : string 타입, 현재 요청이 coffee manager 용인지, 각 장비용인지 구분.
      * "D" : 디바이스 용.
    - device_index : 숫자 타입, 각 장비용일 경우, coffee manager에서 관리하는 해당 장비의 인덱스 값.
      * 0 이 아닌 양수 : 장비 인텍스 값.
    - action_code : string 타입, 실행 할 요청.
      * "t" : (소문자 알파벳 t 임) device transmit request  라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0~255 값
     - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0~255 값
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : 실패 또는 취소 시 data_field 값은 string
      * "H" : 성공시, data_field 값은 16진수 형식의 string
    - data_field : 
      * 실행 성공하면 : 16진수 형식의 string
      * 실행 실패하면 : "error" 단일 요소 string array
      * 실행 중 취소되면 "cancel" 단일 요소 string array


