%ProgramData%/elpusk/00000006/coffee_manager/service/  또는

%ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/ 에 존재하는 dll 로 [[kernel]] 에 의해 사용된다.

이 dll 의 규격은 다음과 같다.
- WIN32 정규화 dll
- x86 용 32 비트 dll.
- 비동기 3 개의 함수를 노출한다. 


콜백 함수 프로토타입은

`typedef int(__stdcall* type_fun_sd_device_io)(
void* p_dev
,unsigned long n_tx
, const unsigned char* ps_tx
, unsigned long* pn_rx
, unsigned char* ps_rx
);`

`typedef int(__stdcall* type_fun_sd_device_cancel)(void* p_dev);`

-  type_fun_sd_device_io 의 리턴값은 1 : 성공, 0 : 현재 진행 중, -1 : 에러

- type_fun_sd_device_cancel 의 리턴값은 1 : 성공, 0 : 에러


exported function 프로토타입은 

`typedef void (__stdcall *type_cb_sd_execute)(
unsigned long n_result
, unsigned long n_session
, const wchar_t *pss_multistring_response
, void* p_user);`

`int __stdcall sd_execute(
 unsigned long n_session
, const wchar_t* ps_device_path
, const type_fun_sd_device_io p_fun_sd_device_io
, void* p_dev
, const wchar_t *pss_multistring_parameter
, size_t n_multistring_parameter_byte_unit
, const type_cb_sd_execute cb
, void *p_user);`

`int __stdcall sd_cancel(
unsigned long n_session
, const wchar_t* ps_device_path
, const type_fun_sd_device_cancel p_fun_sd_device_cancel
, void* p_dev  
);
`

`
void __stdcall sd_removed(unsigned long n_session);
`

- sd_execute 함수는 [[kernel]] 이 execute 명령을 실행 할 때, 호출되는 함수이다.
   - 요청한 execute 명령 시작을 성공하면 1을, 실패하면 0을 반환한다.
   - n_session 는 현재 [[kernel]]이 이 소속되어 있는 session 의 번호로, cb 함수를 콜백 할 때 사용 한다.
   - ps_device_path 는 현재 사용하는 장비의 path를 나타내며, path를 사용하지 않는 service 실행의 경우, NULL 이다.
   - ps_device_path 에서 장비의 기본 정보를 얻을 수 있다.
   - p_fun_sd_device_io 요청한 명령이 어떤 장비를 사용하는 경우, 그 장비 입출력을 지원하는 함수의 포인터이다.
   - p_dev 는 p_fun_sd_device_io 를 호출 할때, 첫번째 인자로 사용된다.
   - pss_multistring_parameter 는 [[kernel]] 에 의해 할당된 버퍼의 주소로, 함수의 파라메타가 [[c언어 multi string]] 형식으로 저장된다.
   - n_multistring_parameter_byte_unit 는 pss_multistring_parameter 버퍼의 크기를 바이트 단위로 나타낸다.
   - p_user 는 coffee manager 가 내부적으로 사용하는 것으로 사용자가 cb 호출 할 때, 네번째 파라메타로 사용된다.
   - cb 는 execute 함수가 비동기적으로 처리 될 때, 처리가 종료 됐음을 알리기 위해, 사용자가 호출해야 하는 콜백 함수.
   - cb 의 pss_multistring_response 는 cb 를 사용자가 호출 할때, 응답으로 주어야 하는  [[c언어 multi string]] 형식의 값이다.
   - cb 의 n_session 는 session 번호로, coffee manager 가 제공한 값을 그냥 사용자가 cb 호출시 사용한다.
   - cb 의 p_user 는 콜백 함수 cb 를 실행 할때 , 네번째 파라메타로 주어야 값으로, 사용자는 cb 호출 시, sd_execute 의 p_user 인자를 그대로 cb 에 넘겨주면 된다.
   - 콜백 함수 cb 가 호출할 때, 첫 인자로 주어야하는 unsigned long n_result 의 값은
      - 0x00000000 이면 처리 성공. 이 때 coffee manager 는 pss_multistring_response 에 주어진 string array 앞에 "success" 를 추가 해서, 클라이언트에게 송신.( **"success"를 service dll 에서 추가 하면 아니아니됨** )
      - 0x80000000 이면 처리 실패. 이 때 coffee manager 는 pss_multistring_response 에 주어진 string array 앞에 "error" 를 추가 해서, 클라이언트에게 송신.( **"error"를 service dll 에서 추가 하면 아니아니됨** )
      - 0x40000000 이면 처리 취소. 이 때 coffee manager 는 pss_multistring_response 에 주어진 string array 앞에 "cancel" 를 추가 해서, 클라이언트에게 송신.( **"cancel"를 service dll 에서 추가 하면 아니아니됨** )

- sd_cancel 함수는 동기적으로 현재 [[kernel]]이 실행 중인 service dll 의 명령을 취소 한다.
   - 요청한 cancel 명령 시작을 성공하면 1을, 실패하면 0을 반환한다.
   - n_session 는 현재 [[kernel]]이 이 소속되어 있는 session 의 번호로, 디버그 용도로 사용된다.
   - ps_device_path 는 현재 사용하는 장비의 path를 나타내며, path를 사용하지 않는 service 실행의 경우, NULL 이다.
   - ps_device_path 에서 장비의 기본 정보를 얻을 수 있다.
   - p_fun_sd_device_cancel 가 null 이 아니면, 사용자는 현재 수행 중인 장비 작업을 취소하기 위해서 p_fun_sd_device_cancel을 호출해야 한다.
   - p_dev 는 p_fun_sd_device_io 를 호출 할때, 첫번째 인자로 사용한다.
   - 취소된 sd_execute 는 콜백 함수 cb 를 n_result 값 0x40000000 를 가지고 호출 하고, 이 때 coffee manager 는 pss_multistring_response 에 주어진 string array 앞에 "cancel" 를 추가 해서, 클라이언트에게 송신.( **"cancel"를 service dll 에서 추가 하면 아니아니됨** )

- sd_removed 함수는 어떤 session 이 삭제 될때 coffee manager 에 의해 호출된다. service dll 설계자는 이 때 session 관련 자원을 정리 할 수 있다.
  - n_session 제거되는 session 의 번호.

