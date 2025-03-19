이 request 는 서버에게 특정 장비와 통신채널을 연결하도록 요청한다.


이 request 에 사용되는 데이타  이름과 값은 다음과 같다.
  * **클라이언트 송신**
    - request_type : string 타입, 전송 방향.
      * "T" : 클라이언트에서 서버로 전송.
    - session_number: 숫자 타입, 서버와 클라이언트 간에 형성된 session 번호.
      * 16진수로 표현 했을때, 0xFFFFFFFF 가 아닌 양의 정수.
    - packet_owner : string 타입, 현재 요청이 coffee manager 용인지, 각 장비용인지 구분.
      * "D" : 디바이스 용.
    - device_index : 숫자 타입, 각 장비용일 경우, coffee manager에서 관리하는 해당 장비의 인덱스 값.
      * 0 : 아직 장비 인텍스 값을 모르므로 "0".
    - action_code : string 타입, 실행 할 요청.
      * "o" : (소문자 알파벳 o 임) device open request 라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0
     - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : data_field 값은 string 는 특수 장비(lpu237 ibutton)의 경우 string array.
    - data_field : string로 
      * 사용하려는 장비의 path( string array의 경우는 첫째 인자)
      * 특수 장비(lpu237 ibutton)의 경우, 두 번째 인자가  "share" 이면, 다수의 클라이언트가 장비 수신을 공유하는 shared mode로 열기 시도.

  * **클라이언트 수신**
    - request_type : string 타입, 전송 방향.
      * "R" : 서버에서 클라이언트로 전송.
    - session_number: 숫자 타입, 서버와 클라이언트 간에 형성된 session 번호.
      * 16진수로 표현 했을때, 0xFFFFFFFF 가 아닌 양의 정수.
    - packet_owner : string 타입, 현재 요청이 coffee manager 용인지, 각 장비용인지 구분.
      * "D" : 디바이스 용.
    - device_index : 숫자 타입, 각 장비용일 경우, coffee manager에서 관리하는 해당 장비의 인덱스 값.
      * 0 이 아닌 양수 : 이 request가 성공하면 통신채널이 연결된 장비의 인덱스 값.
      * 0 : 이 request 는 실패.
    - action_code : string 타입, 실행 할 요청.
      * "o" : (소문자 알파벳 o 임) device open request 라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0
     - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : data_field 값은 string
    - data_field : string array 로 
      * 실행 성공하면 : "success"
      * 실행 실패하면 : "error"

