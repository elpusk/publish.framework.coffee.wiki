이 request 는 독립 bootloader 실행에 필요한 정보를 설정, firmware 업데이트 실행 하는 기능을 한다.
이 request 에 의해 firmware 업데이트 가 실행되면, [[임시 폴더]]에 이미 저장되어 있는 firmware 파일을 가지고, 장비의 firmware 를 업데이트 한다.

따라서 bootloader  실행 전, firmware 파일은 저장되어 있어야 하고, firmware 를 저장하기 위해서는 [[file operation]] request 의 firmware-create sub request 를 사용한다.

업데이트가 완료되면 coffee_manager 는 비록 장비가 재시작 하지 않아도, "plugged in device" 시스템 이벤트를 클라이언트에게 전송해야 한다. 물론 장비가 reset 되서 "plugged in device" 시스템 이벤트가 발생하는 bootloader 의 경우에는 추가적인 생성되는 시스템 이벤트는 없다.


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
      * "B" :  independent bootloader request  라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 장비 마다 다르고, lpu237 장비의 경우 0 사용
     - out_id : 숫자 타입
       * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
       * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
       * 장비 마다 다르고, lpu237 장비의 경우 0 사용
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : data_field 값은 string, 특별한 명령을 실행.
    - data_field :  
      * data_field_type 이 "S" 일 경우, data_field 값이 string array 로 첫 문자열이 "start" 이면, bootloader에게 firmware update 실행 명령을 장비에 전송한다.
      * data_field_type 이 "S" 일 경우, data_field 값이 string array 로 첫 문자열이 "set" 이면, 이 후 문자열을 2개씩 key-value pair 형태로 값을 저장하여, bootloader 실행에 사용 하도록 한다. key-value pair 의 종류는 bootloader 에 따라 다르다.
      * key 값이 "_cf_bl_progress_" 이고, value 가 "true" 이면, 서버는 bootloader 에 의한 firmware update 상황을 계속 클라이언트에게 전송한다.
      * key 값이 "_cf_bl_window_" 이고, value 가 "true" 이면, 서버는 독립적인 윈도우를 생성해서 firmware update 상황을 화면에 표시 한다.
      * key 값이 "_cf_bl_path_" 이면, value 은 독립 bootloader 의 디바이스 경로 값이다.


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
      * "B" :  independent bootloader request  라는 것을 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 장비 마다 다르고, lpu237 장비의 경우 0 사용
     - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 장비 마다 다르고, lpu237 장비의 경우 0 사용
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : 실패 또는 취소 시 data_field 값은 string
    - data_field : 
      * 실행 성공하면 : "success" 단일 요소 string array 또는 
      * 실행 실패하면 : "error" 단일 요소 string array
      * 만약 "_cf_bl_progress_"  key 값이 "true" 이면, "success" 또는 "error" 후에, 현재 진행 중인 step(zero base ), 진행해야 할 모든 step 의 수, 기타 메시지 를 추가로 step 이 종료 될때 까지 서버는 계속 클라이언트에게 메시지를 보낸다. 


  * **lpu237 장비의 예상 시나리오**
    - [[file operation]] request 의 "firmware"-"create" sub request 로 firmware 파일을 coffee_manager 에 복사.
    - 현재 장비의 bootloader 를 실행한다.( 현재 장비는 close 되고, 실행된 bootloader 가 인식되어야 함.)
    - 실행된 bootloader 가 인식되면, [[get device list request]] 명령으로 bootloader 의 장비 경로를 얻는다.
    - [[device open request]] 로 bootloader 를 오픈한다.( session 이 변경 되어서는 안된다. )
    - 클라이언트에서 data_field_type 이 "S", data_field 는 string array로 "set","_cf_bl_path_", 독립 bootloader 의 디바이스 경로 문자열. : [[elpusk hid bootloader]] 를 선택하기 위해 필요한 파라메타.
    - 클라이언트에서 data_field_type 이 "S", data_field 는 string array로 "set","model_name", model name 문자열. : [[elpusk hid bootloader]] 에 필요한 파라메타.
    - 클라이언트에서 data_field_type 이 "S", data_field 는 string array로 "set","system_version", system version 문자열  : [[elpusk hid bootloader]] 에 필요한 파라메타.(예"1.2.3.4").
    - 클라이언트에서 data_field_type 이 "S", data_field 는 string array로 "start". :  firmware update 시작.
    - firmware update가 끝나면, 자동으로 firmware 가 실행되는데 이 때 [[file operation]] request 의 "firmware"-"delete" sub request 로 coffee_manager 에 복사되었던 파일을 삭제 한다.




