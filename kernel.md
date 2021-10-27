[[coffee_manager.exe]] 버전 1.8 부터 추가된 기능.

사용자는 kernel을 통해 [[coffee_manager.exe]] 에 등록된 [[service dll]] 중,

%ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/ 에 있는 엘퍼스크에서 만든 [[service dll]]과

%ProgramData%/elpusk/00000006/coffee_manager/service/ 에 있는 엘퍼스크 외에서 만든 [[service dll]] 를 사용 할 수 있다.

현재  [[coffee_manager.exe]] 버전 1.8 의 kernel 이  처리 할 수 있는 명령은 아래와 같다.
( 이 명령은 [[coffee_manager.exe]]의 [[kernel operation]] 에세 data_field 값이 된다. )
1. packet_owner 가 coffee manager 경우

   1.1. kernel [[service dll]] 로드.
      -  "load service default/xxx.dll" 라고 전송.( xxx.dll 은 이름에 공백이 포함 될수 없다. "default/" 는 생략 가능. )
         -  %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/ 폴더에 xxx.dll 있고, 인식 가능한(등록되어 있는) dll 이면, kernel 은 dll 를 load 하여 사용 준비를 한다.
         - 사용 준비성공 하면 "success" 를 아니면 "error"를 반환한다.(이 string 은 응답 string array 의 1번째 문자열)
      -  "load service 3thpart/xxx.dll" 라고 전송.( xxx.dll 은 이름에 공백이 포함 될수 없다. )
         - %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/  폴더에 xxx.dll 있고, 인식 가능한(등록되어 있는) dll 이면, kernel 은 dll 를 load 하여 사용 준비를 한다.
         - 사용 준비성공 하면 "success" 를 아니면 "error"를 반환한다.(이 string 은 응답 string array 의 1번째 문자열)

   1.2. kernel [[service dll]] 언로드.
      -  "unload service default/xxx.dll" 라고 전송.( xxx.dll 은 이름에 공백, / 이 포함 될수 없다. "default/" 는 생략 가능. )
         -  %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/ 폴더에 xxx.dll 있고, 인식 가능한(등록되어 있는) dll 이고, 현재 dll 이 로드되어 있으면, kernel 은 dll 를 unload 한다.
         - 사용 준비성공 하면 "success" 를 아니면 "error"를 반환한다.(이 string 은 응답 string array 의 1번째 문자열)
      -  "unload service 3thpart/xxx.dll" 라고 전송.( xxx.dll 은 이름에 공백, / 이 포함 될수 없다. )
         - %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/  폴더에 xxx.dll 있고, 인식 가능한(등록되어 있는) dll 이면, 현재 dll 이 로드되어 있으면, kernel 은 dll 를 unload 한다.
         - 언로드성공 하면 "success" 를 아니면 "error"를 반환한다.(이 string 은 응답 string array 의 1번째 문자열)

   1.3. kernel [[service dll]] 기능 실행.
      -  "execute service default/xxx.dll" 라고 전송.
         - kernel 은 로드된 [[service dll]] 중, default/xxx.dll를 찾아 xxx.dll 의 execute 라는 함수를 실행 시킨다.
         - request 로 수신된 string array에서 "execute service default/xxx.dll" 다음에 나오는 string 들은 16비트 유니코드의 [[c언어 multi string]] 형식으로 변경해서 execute 함수의 인자값으로 사용된다.
         - 요청 사항 처리 실패면 "error" 으로 응답.(이 string 은 응답 string array 의 1번째 문자열)
         - 비동기로 처리된 요청은 나중에 작업이 완료 되면, "success" 또는 "error" 로 시작하는 string array 가 클라이언트로 추가 전송 된다.
      -  "execute service 3thpart/xxx.dll" 라고 전송.
         - kernel 은 로드된 [[service dll]] 중, 3thpart/xxx.dll를 찾아 xxx.dll 의 execute 라는 함수를 실행 시킨다.
         - request 로 수신된 string array에서 "execute service 3thpart/xxx.dll" 다음에 나오는 string 들은 16비트 유니코드의 [[c언어 multi string]] 형식으로 변경해서 execute 함수의 인자값으로 사용된다.
         - _**execute 함수의 인자값은 [[c언어 multi string]] 형식으로 변환되기 때문에, 인자값의 문자열들 중, 문자가 없는 문자열은 제거되므로, [[service dll]] 프로토콜 설계시 주의 해야한다.**_
         - 요청 사항 처리 실패면 "error" 으로 응답.(이 string 은 응답 string array 의 1번째 문자열)
         - 비동기로 처리된 요청은 나중에 작업이 완료 되면, "success", "cancel" 또는 "error" 로 시작하는 string array 가 클라이언트로 추가 전송 된다.

   1.3. kernel [[service dll]] 취소.
      - 취소된 execute 는 data_field 가 "cancel" 로 시작하는 string array 로 응답한다.
      - "cancel service default/xxx.dll" 라고 전송
         - 응답은 [[device cancel request]] 처럼 성공하면, "success", 실패 하면 "error" 가 된다.
      - "cancel service 3thpart/xxx.dll" 라고 전송
         - 응답은 [[device cancel request]] 처럼 성공하면, "success", 실패 하면 "error" 가 된다.

   1.4. kernel 장비 관련 기능.
      - "list device" 라고 전송.
         - request 로 수신된 string array에서 "list device" 다음으로, device_filter 를 나타내는 string 이 2번째 문자열이 될 수 있다.
         - [[get device list request]] 와 동일 한 기능을 수행 한다.
         - device_filter 는 [[get device list request]] request 의 data_field 와 동일한 형식을 한다.
         - 즉 device_filter "hid#vid_xxxx&pid_yyyy&mi_zz" 나 "usb#vid_xxx&pid_yyyy&mi_zz" 형식이 된다.
         - device_filter 가 없으면, 모든 장비 리스트를 반환.
         - 성공하면  [[get device list request]] 와 동일 하게 response 의 data_field에  path 를 string array 형태로 전송.
         - 실패하면  [[get device list request]] 와 동일 하게 response 의 data_field 값은 없다.

2. packet_owner 가 장비인 경우
      - request 의 device_index 에는 해당 장비의 device index 값이 설정 되어야 한다.(request 의 일반 정의 처럼)
      - "open device" 라고 전송.
         - request 로 수신된 string array에서 "open device" 다음으로, open 하려는 장비의 path를 나타내는 string 온다.
         - [[device open request]] 와 동일 한 기능을 수행 한다.
         - 응답도 [[device open request]] 와 동일 하게 성공하면, "success", 실패 하면 "error" 가 된다.
         - 응답시 [[device open request]] 와 동일 하게 성공하면, device_index 에 0 이 아닌 양수로 통신채널이 연결된 장비의 인덱스 값.
      - "close device" 라고 전송.
         - [[device close request]] 와 동일 하게, device_index 에 닫으려는 장비의 device index 값이 온다.
         - [[device close request]] 와 동일한 기능 수행.
         - 응답도 [[device close request]] 와 동일 하게 성공하면, "success", 실패 하면 "error" 가 된다.
      - "execute service default/xxx.dll" 라고 전송
         - request 의 device_index 에 사용 할 장비의 device index 값이 온다.
         - request 로 수신된 string array에서 두 번째 이후에 나오는 string 들은 16비트 유니코드의 [[c언어 multi string]] 형식으로 변경해서 execute 함수의 인자값으로 사용된다.
         - 요청 사항 처리 실패면 "error" 으로 응답.(이 string 은 응답 string array 의 1번째 문자열)
         - 비동기로 처리된 요청은 나중에 작업이 완료 되면, "success", "cancel" 또는 "error" 로 시작하는 string array 가 클라이언트로 추가 전송 된다.
      -  "execute service 3thpart/xxx.dll" 라고 전송.
         - request 의 device_index 에 사용 할 장비의 device index 값이 온다.
         - request 로 수신된 string array에서 두 번째 이후에 나오는 string 들은 16비트 유니코드의 [[c언어 multi string]] 형식으로 변경해서 execute 함수의 인자값으로 사용된다.
         - _**execute 함수의 인자값은 [[c언어 multi string]] 형식으로 변환되기 때문에, 인자값의 문자열들 중, 문자가 없는 문자열은 제거되므로, [[service dll]] 프로토콜 설계시 주의 해야한다.**_
         - 요청 사항 처리 실패면 "error" 으로 응답.(이 string 은 응답 string array 의 1번째 문자열)
         - 비동기로 처리된 요청은 나중에 작업이 완료 되면, "success", "cancel" 또는 "error" 로 시작하는 string array 가 클라이언트로 추가 전송 된다.
      - "cancel service default/xxx.dll" 라고 전송
         - request 의 device_index 에 사용 할 장비의 device index 값이 온다.
         - 응답은 [[device cancel request]] 처럼 성공하면, "success", 실패 하면 "error" 가 된다.
      - "cancel service 3thpart/xxx.dll" 라고 전송
         - request 의 device_index 에 사용 할 장비의 device index 값이 온다.
         - 응답은 [[device cancel request]] 처럼 성공하면, "success", 실패 하면 "error" 가 된다.
