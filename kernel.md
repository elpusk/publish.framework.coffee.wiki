[[coffee_manager.exe]] 버전 1.8 부터 추가된 기능.

사용자는 kernel을 통해 [[coffee_manager.exe]] 에 등록된 [[service dll]] 중,

%ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/ 에 있는 엘퍼스크에서 만든 [[service dll]]과

%ProgramData%/elpusk/00000006/coffee_manager/service/ 에 있는 엘퍼스크 외에서 만든 [[service dll]] 를 사용 할 수 있다.

현재  [[coffee_manager.exe]] 버전 1.8 의 kernel 이  처리 할 수 있는 명령은 아래와 같다.
( 이 명령은 [[coffee_manager.exe]]의 [[kernel operation]] 에세 data_field 값이 된다. )
1. kernel [[service dll]] 로드.
   -  "load service default/xxx.dll" 라고 전송.( xxx.dll 은 이름에 공백이 포함 될수 없다. "default/" 는 생략 가능. )
      -  %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/ 폴더에 xxx.dll 있고, 인식 가능한(등록되어 있는) dll 이면, kernel 은 dll 를 load 하여 사용 준비를 한다.
      - 사용 준비성공 하면 "success" 를 아니면 "error"를 반환한다.(이 string 은 응답 string array 의 1번째 문자열)
   -  "load service 3thpart/xxx.dll" 라고 전송.( xxx.dll 은 이름에 공백이 포함 될수 없다. )
      - %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/  폴더에 xxx.dll 있고, 인식 가능한(등록되어 있는) dll 이면, kernel 은 dll 를 load 하여 사용 준비를 한다.
      - 사용 준비성공 하면 "success" 를 아니면 "error"를 반환한다.(이 string 은 응답 string array 의 1번째 문자열)

2. kernel [[service dll]] 언로드.
   -  "unload service default/xxx.dll" 라고 전송.( xxx.dll 은 이름에 공백, / 이 포함 될수 없다. "default/" 는 생략 가능. )
      -  %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/ 폴더에 xxx.dll 있고, 인식 가능한(등록되어 있는) dll 이고, 현재 dll 이 로드되어 있으면, kernel 은 dll 를 unload 한다.
      - 사용 준비성공 하면 "success" 를 아니면 "error"를 반환한다.(이 string 은 응답 string array 의 1번째 문자열)
   -  "unload service 3thpart/xxx.dll" 라고 전송.( xxx.dll 은 이름에 공백, / 이 포함 될수 없다. )
      - %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/  폴더에 xxx.dll 있고, 인식 가능한(등록되어 있는) dll 이면, 현재 dll 이 로드되어 있으면, kernel 은 dll 를 unload 한다.
      - 언로드성공 하면 "success" 를 아니면 "error"를 반환한다.(이 string 은 응답 string array 의 1번째 문자열)

3. kernel [[service dll]] 기능 실행.
   -  "execute service default/xxx.dll" 라고 전송.
      - kernel 은 로드된 [[service dll]] 중, default/xxx.dll를 찾아 xxx.dll 의 execute 라는 함수를 실행 시킨다.
      - request 로 수신된 string array에서 "execute service default/xxx.dll" 다음에 나오는 string 들은 16비트 유니코드의 [[c언어 multi string]] 형식으로 변경해서 execute 함수의 인자값으로 사용된다.
      - 요청 사항 정상 처리 종료면 "success" 으로 응답.(이 string 은 응답 string array 의 1번째 문자열), 이 후에( 2번째 부터) 나오는 문자열은 추가 응답 데이터.
      - 요청 사항 처리 실패면 "error" 으로 응답.(이 string 은 응답 string array 의 1번째 문자열)
      - 요청 사항이 비동기로 처리 되면, "pending"  으로 응답.(이 string 은 응답 string array 의 1번째 문자열)
      - 비동기로 처리된 요청은 나중에 작업이 완료 되면, "success" 또는 "error" 로 시작하는 string array 가 클라이언트로 추가 전송 된다.
   -  "execute service 3thpart/xxx.dll" 라고 전송.
      - kernel 은 로드된 [[service dll]] 중, 3thpart/xxx.dll를 찾아 xxx.dll 의 execute 라는 함수를 실행 시킨다.
      - request 로 수신된 string array에서 "execute service 3thpart/xxx.dll" 다음에 나오는 string 들은 16비트 유니코드의 [[c언어 multi string]] 형식으로 변경해서 execute 함수의 인자값으로 사용된다.
      - 요청 사항 정상 처리 종료면 "success" 으로 응답.(이 string 은 응답 string array 의 1번째 문자열), 이 후에( 2번째 부터) 나오는 문자열은 추가 응답 데이터.
      - 요청 사항 처리 실패면 "error" 으로 응답.(이 string 은 응답 string array 의 1번째 문자열)
      - 요청 사항이 비동기로 처리 되면, "pending"  으로 응답.(이 string 은 응답 string array 의 1번째 문자열)
      - 비동기로 처리된 요청은 나중에 작업이 완료 되면, "success", "cancel" 또는 "error" 로 시작하는 string array 가 클라이언트로 추가 전송 된다.
