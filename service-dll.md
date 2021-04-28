%ProgramData%/elpusk/00000006/coffee_manager/service/  또는

%ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/ 에 존재하는 dll 로 [[kernel]] 에 의해 사용된다.

이 dll 의 규격은 다음과 같다.
- WIN32 정규화 dll
- x86 용 32 비트 dll.
- 3 개의 함수를 노출한다. 

프로토타입은 

`void __stdcall sd_initialize();`

`void __stdcall sd_uninitialize();`

`typedef void (__stdcall *type_cb_sd_execute)(unsigned long n_result, unsigned long n_session, const wchar_t *pss_multistring_response, void* p_user);`

`void __stdcall sd_execute(
wchar_t *pss_multistring_return
, size_t n_multistring_return_byte_unit
, const wchar_t *pss_multistring_parameter
, size_t n_multistring_parameter_byte_unit
, const type_cb_execute cb, unsigned long n_session, void *p_user);`

- sd_initialize 함수는 [[kernel]] 이 load 명령을 수행 할 때, LoadLibrary 성공 후, 자동으로 실행하는 함수로, [[service dll]] 개발자가 필요하다고 판단되는 초기화 기능을 한다.
- sd_uninitialize 함수는 [[kernel]] 이 이 unload 명령을 수행 할 때, FreeLibrary 직전에, 자동으로 호출하는 함수,  [[service dll]] 개발자가 dll 사용 종료 전에 필요한 정리를 한다.
- sd_execute 함수는 [[kernel]] 이 execute 명령을 실행 할 때, 호출되는 함수이다.
   - pss_multistring_return 는 [[kernel]] 에 의해 할당된 버퍼의 주소로, 함수의 리턴값이 [[c언어 multi string]] 형식으로 저장된다. 이 버퍼는 최소 18바이트 이상 이어야 한다.
   - n_multistring_return_byte_unit 는 pss_multistring_return 버퍼의 크기를 바이트 단위로 나타낸다. 18 이상의 값을 갖는다.( "success","error","pending" 중 가장 긴 문자열의 길이가 7자 이므로 [[c언어 multi string]] 형식 상, 끝에 2자가 추가 되고, 각 문자는 2바이트 이므로 (7+2)*2 = 18 바이트가 된다. )
   - pss_multistring_parameter 는 [[kernel]] 에 의해 할당된 버퍼의 주소로, 함수의 파라메타가 [[c언어 multi string]] 형식으로 저장된다.
   - n_multistring_parameter_byte_unit 는 pss_multistring_parameter 버퍼의 크기를 바이트 단위로 나타낸다.
   - sd_execute 함수의 리턴 값으로 pss_multistring_return 에 처음 문자열이 "pending" 이면, 비동기 처리가 시작 되었고, 작업이 종료되면 결과는 콜백 함수 cb 가 호출되어  클라이언트에게 전송 될 것이다.
   - cb 는 execute 함수가 비동기적으로 처리 될 때(pss_multistring_return 에 처음 문자열이 "pending"), 처리가 종료 되면, 호출되는 콜백 함수.
   - cb 의 pss_multistring_response 는 cb 가 콜백 될 때, 응답으로 주어지는  [[c언어 multi string]] 형식의 값이다.
   - cb 의 n_session 는 session 번호로, coffee manager 가 제공한 값을 service dll 은 그냥 cb 호출시 제공한다.
   - n_session 는 cb 의 n_session 과 동일 한 값으로 service dll 은 coffee manager 가 제공한 값을 그냥 cb 호출시 제공한다.
   - p_user 는 콜백 함수 cb 가 실행 될 때 , 네번째 파라메타로 주어지는 값으로 사용자가 결정한다.
   - 콜백 함수 cb 가 호출될 때, 첫 인자로 주어지는 unsigned long n_result 의 값은
      - 0x00000000 이면 처리 성공. 이 때 coffee manager 는 pss_multistring_response 에 주어진 string array 앞에 "success" 를 추가 해서, 클라이언트에게 송신.
      - 0x80000000 이면 처리 실패. 이 때 coffee manager 는 pss_multistring_response 에 주어진 string array 앞에 "error" 를 추가 해서, 클라이언트에게 송신.
      - 0x40000000 이면 처리 취소. 이 때 coffee manager 는 pss_multistring_response 에 주어진 string array 앞에 "cancel" 를 추가 해서, 클라이언트에게 송신.
