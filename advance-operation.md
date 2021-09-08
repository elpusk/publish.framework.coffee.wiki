이 request 는 [[coffee_manager.exe]] 의 추가적 기능 실행을 요청한다.


[[coffee_manager.exe]] 는 파일 생성, 열기, 닫기, 저장, 삭제, 추가를 할 수 있다. 디렉토리 개념은 지원하지 않는다.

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
      * "A" : advance operation
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0.
    - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "H" : data_field 값은  16진수로 표시된 바이너리 string 으로 이 요청에서는 사용 불가.
      * "S" : string array 로 advance operation 을 나타낸다.
    - data_field : string array 로 
      * 첫 문자열이 "set_session_name" 이면, 두번째 문자열은 현재 session의 이름으로 설정된다. 만약 두번째 문자열이 없으면, session의 이름이 자동 생성되어 설정 된다. 현재 session 에 이름이 이미 있으면, 이 요청은 실패한다.( 이하 set_session_name 요청 )
      * 첫 문자열이 "get_session_name" 이면, 클라이언트는 현재 session의 이름을 응답으로 받게 된다.( 이하 get_session_name 요청 )
      * 첫 문자열이 "send_data_to_session" 이면, 두번째 문자열은 세번째 이상 문자열을 받을 session 의 이름, 세번째 이상 문자열은 전송 할 데이타 문자열. 두번째 문자열의 session 이름을 갖는 session 이 없으면, 이 요청은 실패한다. 이 요청을 생성한 session은 session 이름이 설정되어 있어야 하고, session 이름이 없으면 요청은 실패한다.문자열을 받을 session 이 자기 자신 일 경우, 아래 응답만 보낸다.( 이하 send_data_to_session 요청 )
      * 첫 문자열이 "send_data_to_all" 이면, 현재 session 을 제외한 모든 session 에게 두번째 이상에 있는 문자열을 전송한다. 이 요청을 생성한 session은 session 이름이 설정되어 있어야 하고, session 이름이 없으면 요청은 실패한다.( 이하 send_data_to_all 요청 )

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
      * "A" :  advance operation request 라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0.
    - out_id : 숫자 타입.
      *  USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      *  HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      *  이 명령에서는 0.
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : data_field 값은 string array.
    - data_field : string array 로 
      * 실행 성공하면 : 첫 문자열은 "success", 
        - 요청이 set_session_name 이면, 두번째 문자열은 설정된 session 이름을 나타내는 문자열.
        - 요청이 get_session_name 이면, 두번째 문자열은 session 이름을 나타내는 문자열.
        - 요청이 send_data_to_session 이면, 두번째 문자열은 없다.
        - 요청이 send_data_to_all 이면,  두번째 문자열은 없다.
      * 실행 실패하면 : 첫 문자열은 "error"


  * **다른 클라이언트 수신**
    - send_data_to_session 요청의 올바른 경우, 이 request  data_field 세번째 이상에 있는 문자열은 data_field 두번째에 설정된 session 이름이 가리키는 session 으로 전송된다.
    - send_data_to_all 요청의 올바른 경우, 이 request  data_field 이번째 이상에 있는 문자열은 현재 session을 제외한 모든 session 으로 전송된다.
    - request_type : string 타입, 전송 방향.
      * "S" : 서버 내부에서 시스템 이벤트를 발생
    - session_number: 숫자 타입, 서버와 클라이언트 간에 형성된 session 번호.
      * 이 응답을 수신 할 클라이언트의 session 번호. send_data_to_all 요청의 경우 16진수로 표현 했을때, 0xFFFFFFFF
    - packet_owner : string 타입, 현재 요청이 coffee manager 용인지, 각 장비용인지 구분.
      * "M" : coffee manager 용.
    - device_index : 숫자 타입, 각 장비용일 경우, coffee manager에서 관리하는 해당 장비의 인덱스 값.
      * 0 : 이 request는 장비와 상관 없으므로 "0".
    - action_code : string 타입, 실행 할 요청.
      * "A" :  advance operation request 라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0.
    - out_id : 숫자 타입.
      *  USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      *  HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      *  이 명령에서는 0.
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : data_field 값은 string array.
    - data_field : string array 로 
      * 첫 문자열이 "send_data_to_session"
      * 두번째 문자열은 이 request session_number 필드에 해당하는 session 이름.
      * 세번째 이상 문자열은 이 request data_field 두번째 이상 문자열과 동일.