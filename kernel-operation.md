이 request 는 [[coffee_manager.exe]] 의 [[kernel]] 에게 명령을 전달하고, 응답을 얻는다.


[[coffee_manager.exe]] 의 [[kernel]] 에 대한 command user interface 역할을 하는 request 라고 보면 된다. 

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
      * "K" : kernel operation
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
      * "S" : string array 로 [[kernel]] 에 의해 해석 될 명령들
    - data_field : string array 로 
      * 각 문자열은 [[kernel]] 에 의해 해석되어 실행 된다.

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
      * "K" : kernel operation request 라는 것을 나타냄.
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
      * 처음 string 은 올바른 명령으로 수신 했다면 "success" 가 그렇지 않으면 "error" 이 저장된다.
      * 처음에 "success"이고, kernel 에 의한 요청을 실행 했으면, 두번째 string 은 "success"가 된다.
      * 처음에 "success"이고, kernel 에 의한 요청을 실행을 실패하면, 두번째 string 은 "error"가 된다.
      * 처음과 두번째 string을 제외하고, [[kernel]]의 응답이 저장된다.
      * 처음에 "success"이고, 두번째도 "success" 인 상태에서, [[kernel]] 이 요청사항을 정상처리 종료 하면, 세번째 string 은 "success" 가 되고, 네 번째 부터는 추가적 응답 string 들이다.
      * 처음에 "success"이고, 두번째도 "success" 인 상태에서, [[kernel]] 이 요청사항 비동식으로 처리를 시작하면, 세번째 string 은 "pending" 이다.
      * 처음에 "success"이고, 두번째도 "success" 인 상태에서, [[kernel]] 이 요청사항 처리 실패하면, 세번째 string 은 "error" 이다.
