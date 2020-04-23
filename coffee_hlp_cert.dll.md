[[coffee_config.exe]] 에서 수행하는 인증서 관련 기능을 모두 지원하는 helper dll 인다.

지원하는 함수들의  prototype 은 아래와 같다.

ccoffee_hlp_cert.h 파일은 C++ 에서 dll 를  쉽게 사용하도록 제공되는 Wrapper class 인 ccoffee_hlp_cert class  를 정의 한다.

``` cpp
#pragma once

/*
* dll exported function result value
*/
#define	COFFEE_HLP_CERT_RESULT_SUCCESS		0x00000000
#define	COFFEE_HLP_CERT_RESULT_ERROR		0x80000000

unsigned long __stdcall coffee_hlp_cert_create_and_store_cert_for_coffee_manager_w(
	const wchar_t *ps_ca_cert_common_name
	, const wchar_t *ps_cert_common_name
	, const wchar_t *ps_cert_organization_name
	, const wchar_t *ps_file_cert
	, const wchar_t *ps_file_key
);

unsigned long __stdcall coffee_hlp_cert_create_and_store_cert_for_coffee_manager_a(
	const char* ps_ca_cert_common_name
	, const char* ps_cert_common_name
	, const char* ps_cert_organization_name
	, const char* ps_file_cert
	, const char* ps_file_key
);

```

_coffee_hlp_cert_create_and_store_cert_for_coffee_manager_w()_ 와 

_coffee_hlp_cert_create_and_store_cert_for_coffee_manager_a()_ 는 동일 한 기능을 하지만,

 함수 이름이 "**_w**" 로 끝나는 함수는 유니코드 버전이고, 함수 이름이 "**_a**" 로 끝나는 함수는 멀티바이트코드셋(Multi bytes Code Set) 버전 이름이므로, 이  dll 를 사용하는 프로젝트의 특성에 맞게 둘 중 하나를 사용하면 된다.

두 함수의 코드셋을 무시하고 부를때는 그 냥 //coffee_hlp_cert_create_and_store_cert_for_coffee_manager()// 라고 호칭한다.

_coffee_hlp_cert_create_and_store_cert_for_coffee_manager()_ 의 기능은 
  *  TLS(transport layer security) 연결를 위해 사용되는 자체 서명된 root ca(certificate authority) 인증서를 발급.
  *  발급된 root ca 인증서 윈도우즈 인증서 저장 공간에 저장.
  *  발급된 root ca 인증서의 "common name"(일명 CN) 과 동일한 인증서가 이미 저장되어 있다면, 기존 인증서는 삭제.
  *  발급된 root ca 인증서의 개인키로 서명한 서버([[coffee_manager.exe]]) 인증서 발급 및 저장( 파일명 :  [[coffee_server.crt]]).
  *  발급된 서버([[coffee_manager.exe]]) 인증서의 개인키 생성 및 저장( 파일명 : [[ coffee_server.key ]]).

 root ca 인증서 삭제, 저장시 윈도우즈에 의해 확인 대화상자가 표시되는데 꼭 승인해야한다.

_coffee_hlp_cert_create_and_store_cert_for_coffee_manager()_ 의 입력 파라메타는
  * ps_ca_cert_common_name : 발급할  root ca 인증서의 "common name"
  * ps_cert_common_name : 발급할 서버([[coffee_manager.exe]]) 인증서의 "common name"
  * ps_cert_organization_name : 발급할 서버([[coffee_manager.exe]]) 인증서의 "organization name"(일명 O).
  * ps_file_cert : 발급할 서버([[coffee_manager.exe]]) 인증서의 파일명.( 절대패스 포함 )
  * ps_file_key  : 발급할 서버([[coffee_manager.exe]]) 인증서의 개인키 파일명.( 절대패스 포함 )


