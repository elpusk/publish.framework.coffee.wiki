coffee manager 의 server 와 device manager 기능을 담당하는 프로세서이다.

[[coffee_manager.exe]] 는 JSON 형식에 의해 클라이언트와 통신 할 것인데.
# 이 프로토콜에 사용되는 데이타  이름과 값은 다음과 같다.
  - request_type : string 타입, 전송 방향.
     * "T" : 클라이언트에서 서버로 전송.
     * "R" : 서버에서 클라이언트로 전송.
     * "S" : 서버 내부에서 시스템 이벤트를 발생 시키기 위해 사용된다. 클라이언트는 시스템 이벤트 수신 할 것이다.
     * "I" : 서버 내부에서 자체적으로 발생시켜 사용.
  - session_number: 숫자 타입, 서버와 클라이언트 간에 형성된 session 번호.
     * 16진수로 표현 했을때, 0xFFFFFFFF 가 아닌 양의 정수.
  - packet_owner : string 타입, 현재 요청이 coffee manager 용인지, 각 장비용인지 구분.
     * "M" : coffee manager 용.
     * "D" : 각 장비용.
  - device_index : 숫자 타입, 각 장비용일 경우, coffee manager에서 관리하는 해당 장비의 인덱스 값.
     * 장비 관련 명령일 경우는 0 이 아닌 양의 정수.
     * 장비와 관련 없는 명령 (action_code 가 대문자)일 경우는 0.
  - action_code : string 타입, 실행 할 요청.
     * "U" : 서버에서 수신한 패킷에 action_code 값이 없을 때, 서버의 응답에서 사용.
     * "E" : [[echo request]] - coffee manager 는 받은 값을 그대로 송신.
     * "L" : [[get device list request]] - 사용 가능한 장비 리스트 얻기.
     * "S" : [[control show request]] - [[coffee_manager.exe]] 를 화면에 표시(data_field - "show"), 또는 숨김(data_field - "hide").
     * "P" : [[device plugged in notification]] - 서버가 새로운 장비가 연결 되었을 때, request_type을 "S"로 해서, 이 값을 모든 클라이언트에게 보냄.
     * "C" : server( [[coffee_manager.exe]] ) 연결 종료를 위해 javascript library 에서만 사용. 
     * "F" : [[file operation]] - [[coffee_manager.exe 가상 드라이브]]에서 파일 작업을 한다.(v1.6 부터)
     * "A" : ~[[advance operation]] - 확장된 기능을 수행한다.(session 이름 설정, 이름 읽어오기)(v1.8 부터)~
     * "K" : ~[[kernel operation]] - coffee manager 의 [[kernel]] 에게 명령을 전달 한다.(v1.8 부터)~
     * "b" : ~[[independent bootloader request]] - 부트로더 실행 명령에 의해 실행 된 것이 아닌 bootloader(independent bootloader) 에 필요한 정보를 설정하거나 firmware 업데이트를 실행 한다.(v1.8 부터)~
     * "o" : [[device open request]] - 특정 장비 열기.
     * "c" : [[device close request]] - 특정 장비 닫기. request_type 이 "S" 일 경우, 서버가 장비가 제거되어서, 자동으로 장비 닫기를 실행했다는 것을 나타냄.
     * "s" : [[device send request]] - 특정 장비에 데이타 송신.
     * "r" : [[device receive request]] - 특정 장비에 데이타 수신.
     * "t" : [[device transmit request]] - 특정 장비에 데이타 송신 후 수신.
     * "x" : [[device cancel request]] - 특정 장비에서 처리 중인 작업 취소.
     * "0" : [[bootloader request]] - 현재 장비가 사용 중인 bootloader 에 필요한 정보를 설정하거나 bootloader 를실행한다.(v1.7 부터)
  - in_id : 숫자 타입
     * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
     * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
     * 이 값이 미정이면 0 으로 해석한다.
  - out_id : 숫자 타입
     * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
     * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
     * 이 값이 미정이면 0 으로 해석한다.
  - data_field_type : string 타입, data_field 의 값의 데이타 형식.
     * "H" : data_field 값은 16진수로 표시된 바이너리 string.
     * "S" : data_field 값은 string 또는 string array.
  - data_field : string 또는 string array 또는 16진수로 표시된 바이너리 string 타입,서버와 클라이언트 간 송수신 되는 데이타.
     * [[coffee_manager.exe]] 는 바이너리 데이타를 클라이언트로 송신 할 때, 구분자 없는 문자열로 보낸다. 예) 16 진수, 0x00, 0x01, 0x02, 0x03, 0x0A 바이너리 데이타를 "000102030a" 문자열로 클라이언트로 송신.
     * [[coffee_manager.exe]] 는 문자열은 요소가 하나인 utf8 형식의 배열로 클라이언트로 송신.
     * [[coffee_manager.exe]] 는 다중 문자열은 utf8 형식의 문자열의 배열로 클라이언트로 송신.
     * 클라이언트가 바이너리를 송신 할 때는 16진수 형태의 문자열로 표현해야 하며, 각 바이트 간 구분자는 스페이스가 될 수있고, 구분자 없으면 바이너리를 표현한 문자열의 문자수는 2의 배수가 되어야 한다. 예) 16 진수, 0x00, 0x01, 0x02, 0x03, 0x0A 바이너리 데이타를 [[coffee_manager.exe]] 에 송신 할때, "000102030a" 나 "00 01 02 03 0a"로 표현해서 보내야 한다. 
     * data_field_type 가 "H" 타입일 경우, data_field 에 들어 갈 수있는 최대 크기는 바이너리 데이타 변경 했을 때, 1024x1024+1024 bytes( 1.1M bytes ) 임.
     * data_field_type 가 "S" 타입일 경우, data_field 에 들어 갈 수있는 최대 크기는 문자수를 기준으로 1024x1024+1024 문자( 1.1M 문자), 이 문자 개수에는 문자열의 최종 끝을 알리는 두개의 null 문자 개수도 포함되며, string array 일 경우, 각 문자열을 구분하기 위해 삽입되는 1 개의 null 문자도 포함됨. 


# 공용 응답 
  - 수신한 패킷이 JSON 형식에 맞지 않음.
     * request_type : "R"
     * session_number : 수신값 그대로. 또는 패킷에 이 값이 없으면 0xFFFFFFFF
     * packet_owner : 수신값 그대로. 또는 패킷에 이 값이 없으면 "M"
     * device_index : 수신값 그대로. 또는 패킷에 이 값이 없으면 0
     * action_code : 수신값 그대로. 또는 패킷에 이 값이 없으면 "U"
     * in_id : 수신값 그대로. 또는 패킷에 이 값이 없으면 0
     * out_id : 수신값 그대로. 또는 패킷에 이 값이 없으면 0
     * data_field_type : "S"
     * data_field : string array 로 "error", "json"
  - 수신한 패킷의 session 번호와 현재 처리 중인 session 번호 맞지 않음.
     * request_type : "R"
     * session_number : 수신값 그대로.
     * packet_owner : 수신값 그대로.
     * device_index : 수신값 그대로.
     * action_code : 수신값 그대로.
     * in_id : 수신값 그대로.
     * out_id : 수신값 그대로.
     * data_field_type : "S"
     * data_field : string array 로 "error", "session"
  - 수신한 패킷의 request_type이 "T" 가 아닐 때
     * request_type : "R"
     * session_number : 수신값 그대로.
     * packet_owner : 수신값 그대로.
     * device_index : 수신값 그대로.
     * action_code : 수신값 그대로.
     * in_id : 수신값 그대로.
     * out_id : 수신값 그대로.
     * data_field_type : "S"
     * data_field : string array 로 "error", "request_type"

# 에러 원인 문자열 

서버의 응답 중 , "error" 문자열로 에러를 표시하는 경우, 문자열 배열로 "error" 와 에러 원인 문자열을 같이 주는 경우가 있는데, 현재 정의된 에러 원인 문자열은 아래와 같다.
  - "json" : 클라이언트로 부터 받은 JSON 형식 패킷에 에 문제가 있다.
  - "session" : 수신한 패킷의 session 번호와 현재 처리 중인 session 번호 맞지 않음.
  - "request_type": 수신한 패킷의 request_type이 "T" 가 아님.
  - "device_path": 수신한 패킷에 장비 패스가 없음.
  - "device_object": 요청된 장비는 현재 연결되 있지 않음.
  - "action_code": 미지원 action_code.
  - "device_open": 장비 열기 실패 또는 다른 session 에서 사용 중.
  - "device_not_open": 장비에 대해 open 명령을 실행하지 않음.
  - "device_close": 장비 닫기 실패, 또는 이미 닫셨음.
  - "device_operation": 장비와 통신 중 에러 발생.
  - "device_misformat" : 장비 펨웨어 업데이트 요청의 규격에 맞지 않음.
  - "device_subsystem" : coffee manager 의 서부 시스템 실행 중 오류.
  - "device_busy_for_update" : 장비 펨웨어 업데이트 중.
  - "overflow_buffer" : 송/수신 버퍼의 크기를 초과.(v1.8.1 부터)

# 시스템 이벤트 
  - unplugged in device( 장비 제거 )
     * 발생 조건 : 연결이 제거된 장비가 client 에게 오픈 되어 있을 때(open 명령이 실행 되어 있을 때 )
     * 이벤트가 전송되는 곳 : 장비를 오픈한 클라이언트.
     * 이벤트 메시지 형태 : 
          * request_type는 "S"
          * packet_owner 는 "D"
          * action_code 는 "c" - 자동으로 그 device 에 대해 close 가 실행됨을 표시함.
          * data_field_type 는 "S"
          * data_field 에는 하나의 요소만 갖는 string array 로 장비의 path.
  - plugged in device( 장비 연결 )
     * 발생 조건 : 새로운 장비가 연결됨.
     * 이벤트가 전송되는 곳 : 모든 클라이언트.
     * 이벤트 메시지 형태 : 
          * request_type는 "S"
          * session_number 는 0xFFFFFFFF
          * packet_owner 는 "M"
          * action_code 는 "P"
          * data_field_type 는 "S"
          * data_field 에는 하나의 요소만 갖는 string array 로 장비의 path.


# 단일 인스턴스 

이 프로세서는 단일 인스턴스만 허용한다. 
"Global\\1E4EDE9D-CFF8-4D71-A711-805FDC97C250" 라는 이름을 가진 네임디드 뮤텍스를 생성하여, 단일 인스턴스를 유지한다. 따라서 이 이름을 가진  네임디드 뮤텍스 존재 여부를 검사하면, 이 프로세서가 실행 중인 지 알 수 있다.


# 초기화 종료
  * 이 프로세서는 초기화 과정이 웹소켓 모드로 종료되면 "Global\\C4FD5958-8630-4829-894D-F027B8B152CB" 라는 이름을 가진 네임디드 뮤텍스를 생성한다. 따라서 이 이름을 가진  네임디드 뮤텍스 존재 여부를 검사하면, 초기화가 종료 되었는지 알 수있다.
  * 보안 웹소켓 모드로 종료되면 "Global\\38869D39-7A98-4434-BC8F-D6245B68BA54" 라는 이름을 가진 네임디드 뮤텍스를 생성한다. 따라서 이 이름을 가진  네임디드 뮤텍스 존재 여부를 검사하면, 초기화가 종료 되었는지 알 수있다.



# 초기화 파일

이 프로세스는 실행시 초기화 과정에서

* %ProgramData%\\elpusk\\00000006\\coffee_manager\\coffee_manager.xml 파일을 읽어 초기화 하고.


# 로그 파일
* 로그파일 저장 폴더는 %ProgramData%\\elpusk\\00000006\\coffee_manager\\log 이다.
* 생성되는 로그 파일의 이름은 MMDDHHmmss.txt 이다. 예를 들자면 2015년 3월 27일 18시 35분 28초에 이 프로세서가 실행되었고, 로그 생성이 허가 되었다면 로그 파일 이름은 "%ProgramData%\\elpusk\\00000006\\coffee_manager\\log\\0327183528.txt" 가 된다.
* 로그파일 폴더는 없으면 자동 생성한다.
* 이 프로세스 실행시 자동으로 생성된지 7일이 경과 한 로그 파일은 삭제한다.

# 인증서 관련 파일 
* 이 프로세서는 서버인증서를
    *  릴리즈 모드에서는 "%ProgramData%\\elpusk\\00000006\\coffee_manager\\data\\server\\coffee_server.crt"
    *  디버그 모드에서는 "..\\ProgramData\\elpusk\\00000006\\coffee_manager\\data\\server\\coffee_server.crt" 에 있는 것을 사용 한다.

* 서버인증서 개인키 파일은
    *  릴리즈 모드에서는 "%ProgramData%\\elpusk\\00000006\\coffee_manager\\data\\server\\coffee_server.key"
    *  디버그 모드에서는 "..\\ProgramData\\elpusk\\00000006\\coffee_manager\\data\\server\\coffee_server.key" 에 있는 것을 사용 한다.

# 소스 파일들
## coffee_manager.h & coffee_manager.cpp
* CcoffeemanagerApp MFC class.
* CcoffeemanagerDlg main dialog 를 생성하는 CWinApp 의 자식.
* 단일 instance 보장을 위한 name event 생성.
* 초기화 파일에서 설정 로드 후, log 설정.

## coffee_managerDlg.h & coffee_managerDlg.cpp
* CcoffeemanagerDlg MFC class.
* main dialog 로 CDialogEx 의 자식
* 생성자 - 초기 설정에 따라 websocket 서버 설정. 가상 드라이브 폴더 초기화.
* 모든 page 추가 및 제거 요청 처리.
* OnInitDialog()
   * command lind argments 설정.( virtual & realcert option )
   * main page, device page 생성. tab 에 등
   * device filter file 읽고, device filter 설정.
   * ct_universal_dev_manager 초기화 및 device plug in/out event callback 설정.
   * ccontroller 생성 및 ccontroller 에 main page 등록.
   * websocket 서버 생성 및 실행.
   * timer 실행.
   * firmware update를 위한 ccontrol_update hidden 으로 생성.
   * setup compete nameed event signal.
* OnTimer()
   * service 의 프로그램 종료 요청 검사 및 종료 WM_CLOSE post.
* OnDestroy()
   * ct_universal_dev_manager 종료.
   * 모든 page 종료.
* _callback_check_device() - device plug in / out 또는 firmware update 종료 시, ct_universal_dev_manager에 의해 호출되는 callback.

## cserver.h & cserver.cpp
* cserver singleton class.
* websocket 서버의 boost library 종속성을 제거하기 위한 layer class.( 향후 websocket library 변경 대응 )
* websocket 서버 시작, 중지, event callback 함수 제공.
* websocket 서버 실행을 위한 thread 제공.( single thread )
* websocket IO 함수 제공.
* 생성자 - websocket 서버 event callback 함수 설정.(_cb_svr_handshake(), _cb_svr_accept(), _cb_svr_close(), _cb_svr_read(), _cb_svr_write())
* start() - websocket 서버 생성, 시작.
* stop() - websocket 서버 중단, 제거.

## ccontroller.h & ccontroller.cpp
* ccontroller singleton class.
* 전역적으로 device manager, websocket server 와 각 device page 연결 데이터 제공.
   * 각 session 과 session name map.
   * main page에 대한 pointer.
   * 각 device 와 해당 device page map.
   * 각 session 과 해당 device index set ( 하나의 session 에서 다수의 device 를 사용 가능)
* session 생성 시, 필요한 session 번호 생성.
* close_all_device_of_session() - 특정 session에서 사용하는 모든 device를 close.
* push_request_to_client()
   * 특정 websocket client 요청을 해당 page( main or 각 device page )의 작업 queue 에 추가.
* display() - main page display queue 에 표시 할 메시지 추가.

## ccontrol_update.h & ccontrol_update.cpp
* ccontrol_update singleton class.
* firmware update dialog( cupdateDlg class )를 modaless type으로 만들기 위한 class
* modaless 를 위한 thread 제공.
* cupdateDlg dialog 생성, 삭제.
* firmware update 는 단일 실행 지원.(항상 firmware update는 1개씩만 실행 가능)

## cupdateDlg.h & cupdateDlg.cpp
* cupdateDlg MFC class로 CDialog 의 자식.
* ccontrol_update 의 member 로만 사용.
* firmware update 시, 진행 상태를 표시하기 위한 dialog class.

## ct_universal_dev_manager.h
* code_tools library class 중 하나.
* ct_universal_dev_manager singleton class.
* 설정된 **모든** devices 의 plug in, out 데이터를 관리.
* 주기적 device plug in, out 감시하기 위한 worker thread 사용.
* device plug in, out 에 변경이 생기면, CcoffeemanagerDlg 에서 제공하는 callback 함수 호출.
* 장비 독립 bootloader(ct_hal_bootloader) pointer 보관.
* device path 에 연결된 ct_async_dev instance map. 
* 새로운 장비가 연결되면 그 장비를 위한 ct_async_dev 자동 생성.
* 장비가 제거되면, 그 장비를 위한 ct_async_dev 자동 제거.
* 내부에서 각 device type 의 ct_dev_manager를 사용.
* get_bootloader()
   * parameter 로 주어진 session index 에 해당하는 hal_bootloader instance pointer 를 얻음.( 없으면 생성함 )

## ct_dev_manager.h
* code_tools library class 중 하나.
* ct_dev_manager singleton class.
* 각 device type 을 관리하는 manager. 각 type 마다 고유의 manager instance 생성.
* 현재 지원하는 device type은 vendor defined HID, winusb.
* 각 device 를 위한 ct_dev의 자식 class 생성 및 제거.







