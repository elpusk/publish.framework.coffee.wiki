이 request 는 [[coffee_manager.exe]] 가 [[coffee_manager.exe 가상 드라이브]]에서 파일 작업을 하도록 명령한다.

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
      * "F" : file operation
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0.
    - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "H" : data_field 값은  16진수로 표시된 바이너리 string 으로 파일 데이타를 나타낸다.
      * "S" : string array 로 file operation 을 나타낸다.
    - data_field : string array 로 
      * "create", file_name  이면 file_name 라는 이름을 값는 파일 생성을 한다. 동일한 이름의 파일이 있으면 에러. 생성된 파일은 현재 사용 파일로 선택된다.
      * "firmware", "create" 이면 [[coffee_manager.exe 가상 드라이브]]의 [[임시 폴더]]에 [[자동 생성된 firmware 용 파일 이름]]으로 파일을 생성한다. 동일한 이름의 파일이 있으면 에러. 생성된 파일은 현재 사용 파일로 선택된다.
      * "firmware", "delete" 이면 [[coffee_manager.exe 가상 드라이브]]의 [[임시 폴더]]에 있는 현재 session의 firmware 용 파일을 삭제 한다. 그 파일이 선택 중이면 에러.
      * "open", file_name 이면 file_name 파일이 있으면 오픈하다. 해당 이름의 파일이 없으면 에러. 열린 파일은 현재 사용 파일로 선택된다. 파일 쓰시 위치가 자동으로 파일 마지막이된다.
      * "close" 현재 선택된 파일을 닫는다. 해당 이름의 파일이 없으면 에러. 해당 파일을 open 또는 create 한 적이 없으면 에러.
      * "delete" file_name 이면 file_name 파일이 있으면 삭제한다. file_name 현재 선택 중이면 에러.
      * "truncate" 이면 현재 선택된 파일의 크기를 0으로 한다. 
      * "get", "size", 이면 현재 선택된 파일의 크기를 얻는다.( 이하 get-size )
      * "get", "list", [[coffee_manager.exe 가상 드라이브]] 에 있는 파일 목록을 얻는다.( 이하 get-list )
    - data_field : 16진수로 표시된 바이너리 string 면, 현재 선택된 파일의 현재 위치 이진 데이타를 기록한다.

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
      * "F" :  file operation request 라는 것을 나타냄.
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
      * 실행 성공하면 : 첫 문자열은 "success", get-size 명령의 경우, 10진수로 표시된 값이 문자열로 추가됨. get-list 명령의 경우, 파일이름들이 문자열로 추가됨.
      * 실행 실패하면 : 첫 문자열은 "error"
