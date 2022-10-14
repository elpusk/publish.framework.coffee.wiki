이 request 는 현재 PC에 연결된 장비들의 path를 string array 형태로 얻는다.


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
      * "L" : get device list request 를 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0
     - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : data_field 값은 string array.
    - data_field : string array 로 반환할 장비 path list에 대한 filter 역할을 한다.
      * 각 문자열은 hid 드라이버를 사용하는 [[primitive device type]]의 경우에는 "hid#vid_xxxx&pid_yyyy&mi_zz" 형식, winusb 드라이버를 사용하는 [[primitive device type]]의 경우에는 "usb#vid_xxxx&pid_yyyy&mi_zz" 형식이며, [[composite device type]]의 경우에는 1번째 문자열은 장비명, 2번째 문자열은 sub component명이다.
      * 각 문자열이 "hid#vid_xxxx&pid_yyyy&mi_zz" 형식인 경우 : PC에 연결된 장비 중, usb vid, pid 가 등록된 장비 이고,  HID class 이고 vid 가 16진수로 xxxx, pid 가 16진수로 yyyy, interface 번호가 16진수로 zz 인 장비의 path 만 얻는다. 예) HID 장비로 vid 0x134b, pid 0x0206, interface 0x01 은 장비 목록을 얻기 위해서 data field 는 "hid#vid_134b&pid_0206&mi_01" 이다.
      * "usb#vid_xxxx&pid_yyyy&mi_zz" 형식인 경우 : winusb 드라이버를 사용하는 장비로, class 명을 "usb" 로 한다.예) winusb 장비로 vid 0x134b, pid 0x0206, interface 0x01 은 장비 목록을 얻기 위해서 data field 는 "usb#vid_134b&pid_0206&mi_01" 이다.
      * mi가 생략되면, class, vid, pid 조건에 맞는 장비 모두를 나타낸다.
      * mi, pid 가 생략 되면, class, vid 조건에 맞는 장비 모두를 나타낸다.
      * ~"bootloader" , "elpusk", "hid" 3개의 string array 가 오면, 현재 연결된 [[elpusk hid bootloader]] 의 path 를 반환한다.~
      * composite device 인 lpu200의 경우 : 1번째 문자열은 "lpu200" 로 lpu237, lpu-207, lpu208 또는 lpu-208d 라는 특수 장비를 filtering 하게된다.
      * composite device 인 lpu200의 경우 : 2번째 문자열은 특수장비에 속하는 하위 component 를 filtering 하는데 사용된다. 현재는  1번째 문자열이 "lpu200" 일때, 가능한 2번째 문자열은 "msr", "scr0" ~ "scr7", "pcd", "ibutton", "switch0" ~ "switch3" 이다.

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
      * "L" :  get device list request 를 나타냄.
    - in_id : 숫자 타입
      * USB HID 장비에서는 장비로 부터 수신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비로 부터 수신 할 pipe 번호.
      * 이 명령에서는 0
     - out_id : 숫자 타입
      * USB HID 장비에서는 장비에게 송신 할 데이타 레포트 번호.
      * HID 아닌 사용자 정의 USB 장비에서는 장비에게 송신 할 pipe 번호.
      * 이 명령에서는 0
    - data_field_type : string 타입, data_field 의 값의 데이타 형식.
      * "S" : data_field 값은 string array.
    - data_field : string array 로 
      * 실행 성공하면 : path 를 string array 형태로 전송. [[composite device type]] request에 대해서는 [[primitive device type]] path 뒤에 "&" 와 sub component 이름이 추가된 형태의 path가 된다.
      * 실행 실패하면 : 이 필드 값은 없다.
      * composite device 인 lpu200의 경우, request의 data field에 2번째 문자열이 없으면: 성공시, "hid#vid_xxxx&pid_yyyy&mi_zz&msr", "hid#vid_xxxx&pid_yyyy&mi_zz&scr0","hid#vid_xxxx&pid_yyyy&mi_zz&scr1","hid#vid_xxxx&pid_yyyy&mi_zz&scr2","hid#vid_xxxx&pid_yyyy&mi_zz&scr3","hid#vid_xxxx&pid_yyyy&mi_zz&scr4", "hid#vid_xxxx&pid_yyyy&mi_zz&scr5", "hid#vid_xxxx&pid_yyyy&mi_zz&scr6", "hid#vid_xxxx&pid_yyyy&mi_zz&scr7", "hid#vid_xxxx&pid_yyyy&mi_zz&pcd", "hid#vid_xxxx&pid_yyyy&mi_zz&swtich0", "hid#vid_xxxx&pid_yyyy&mi_zz&swtich1", "hid#vid_xxxx&pid_yyyy&mi_zz&swtich2", "hid#vid_xxxx&pid_yyyy&mi_zz&swtich3" 가 된다.
