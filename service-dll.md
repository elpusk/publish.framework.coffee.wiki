%ProgramData%/elpusk/00000006/coffee_manager/service/  또는

%ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/ 에 존재하는 dll 로 [[kernel]] 에 의해 사용된다.

이 dll 의 규격은 다음과 같다.
- WIN32 정규화 dll
- x86 용 32 비트 dll.
- 3 개의 함수를 노출한다. 

프로토타입은 

`void __stdcall initialize(wchar_t *pss_multistring_return, size_t n_multistring_return_byte_unit, const wchar_t *pss_multistring_parameter, size_t n_multistring_parameter_byte_unit);`

`void __stdcall uninitialize(wchar_t *pss_multistring_return, size_t n_multistring_return_byte_unit, const wchar_t *pss_multistring_parameter, size_t n_multistring_parameter_byte_unit);`

`void __stdcall execute(wchar_t *pss_multistring_return, size_t n_multistring_return_byte_unit, const wchar_t *pss_multistring_parameter, size_t n_multistring_parameter_byte_unit);`

- 각 함수의 pss_multistring_return 는 [[kernel]] 에 의해 할당된 버퍼의 주소로, 함수의 리턴값이 [[c언어 multi string]] 형식으로 저장된다.
- 각 함수의 n_multistring_return_byte_unit 는 pss_multistring_return 버퍼의 크기를 바이트 단위로 나타낸다.
- 각 함수의 pss_multistring_parameter 는 [[kernel]] 에 의해 할당된 버퍼의 주소로, 함수의 파라메타가 [[c언어 multi string]] 형식으로 저장된다.
- 각 함수의 n_multistring_parameter_byte_unit 는 pss_multistring_parameter 버퍼의 크기를 바이트 단위로 나타낸다.
- initialize 함수는 [[kernel]] 이 load 명령을 수행 할 때, LoadLibrary 성공 후, 자동으로 실행하는 함수로, [[service dll]] 개발자가 필요하다고 판단되는 초기화 기능을 한다.
- uninitialize 함수는 [[kernel]] 이 이 unload 명령을 수행 할 때, FreeLibrary 직전에, 자동으로 호출하는 함수,  [[service dll]] 개발자가 dll 사용 종료 전에 필요한 정리를 한다.
- execute 함수는 [[kernel]] 이 execute 명령을 실행 할 때, 호출되는 함수이다.
   - execute 함수의 리턴 값으로 pss_multistring_return 에 처음 문자열이 "pending" 이면, 비동기 처리가 시작 되었고, 작업이 종료되면 결과가 클라이언트에게 전송 될 것이다. 
