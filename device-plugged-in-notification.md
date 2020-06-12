이 것은 request가 아니고, 서버가 모든 클라이언트에게 보내는 시스템 이벤트로, 새로운 장비가 연결 되었음을 알린다.



이 request 에 사용되는 데이타  이름과 값은 다음과 같다.
  * **클라이언트 송신**
    - 해당 사항 없음.


  * **클라이언트 수신**
    - request_type : string 타입, 전송 방향.
      * "S" : 서버 내부에서 시스템 이벤트를 발생 시키기 위해 사용된다. 클라이언트는 시스템 이벤트 수신 할 것이다.
    - session_number: 숫자 타입, 서버와 클라이언트 간에 형성된 session 번호.
      * 16진수로 표현 했을때, 0xFFFFFFFF.
    - packet_owner : string 타입, 현재 요청이 coffee manager 용인지, 각 장비용인지 구분.
      * "M" : coffee manager 용.
    - device_index : 숫자 타입, 각 장비용일 경우, coffee manager에서 관리하는 해당 장비의 인덱스 값.
      * 0 : 이 request는 장비와 상관 없으므로 “0”.
    - action_code : string 타입, 실행 할 요청.
      * "P" : (대문자 알파벳 P 임) device plugged in 되었음을 알림.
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
      * 연결된 장비의 path.


