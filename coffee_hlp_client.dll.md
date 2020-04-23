이 dll는 native application이 클라이언트로 [[coffee_manager.exe]] 서버와 보안웹소켓 프로토콜로 통신 할 수 있는 함수를 지원한다.

지원하는 함수들의  prototype 은 아래와 같다.

서버와 통신에 사용되는 모든 함수는 콜백함수를 갖는 비동기식만 지원하다.

ccoffee_hlp_client.h 파일은 C++ 에서 dll 를  쉽게 사용하도록 제공되는 Wrapper class 를 정의 한다.

``` cpp
#ifndef __COFFEE_HLP_CLIENT__
#define	__COFFEE_HLP_CLIENT__

/*
* dll exported function result value
*/
#define	COFFEE_HLP_CLIENT_RESULT_SUCCESS		0x00000000
#define	COFFEE_HLP_CLIENT_RESULT_ERROR			0x80000000
#define	COFFEE_HLP_CLIENT_RESULT_CANCEL			0x40000000

#define	COFFEE_HLP_CLIENT_UNDEFINED_INDEX		0x00000000	//only for coffee_hlp_client_create_before_set_callback()

// for coffee_hlp_client_ctl_show() ' n_show
#define	COFFEE_HLP_CLIENT_CTL_SHOW_SHOW				0x00000001
#define	COFFEE_HLP_CLIENT_CTL_SHOW_HIDE				0x00000000

typedef void (*type_cb_coffee_hlp_client_resolve)(unsigned long n_result, void* p_user);
typedef void (*type_cb_coffee_hlp_client_connect)(unsigned long n_result, void* p_user);
typedef void (*type_cb_coffee_hlp_client_handshake)(unsigned long n_result, void* p_user);
typedef void (*type_cb_coffee_hlp_client_handshake_ssl)(unsigned long n_result, void* p_user);
typedef void (*type_cb_coffee_hlp_client_read)(unsigned long n_result, unsigned long n_device_index , unsigned c_in_id, void* p_user, unsigned long n_rx, const unsigned char *s_rx);
typedef void (*type_cb_coffee_hlp_client_write)(unsigned long n_result, void* p_user);
typedef void (*type_cb_coffee_hlp_client_close)(unsigned long n_result, void* p_user);

#pragma pack(push, 1)   
typedef struct {

	type_cb_coffee_hlp_client_resolve cb_resolve;
	void* p_user_resolve;
	type_cb_coffee_hlp_client_connect cb_connect;
	void* p_user_connect;
	type_cb_coffee_hlp_client_handshake cb_handshake;
	void* p_user_handshake;
	type_cb_coffee_hlp_client_handshake_ssl cb_handshake_ssl;
	void* p_user_handshake_ssl;
	type_cb_coffee_hlp_client_read cb_read;
	void* p_user_read;
	type_cb_coffee_hlp_client_write cb_write;
	void* p_user_write;
	type_cb_coffee_hlp_client_close cb_close;
	void* p_user_close;

}type_cb_coffee_hlp_client_callbacks;
#pragma pack(pop)  

void __stdcall ini_log(void* p_log);

unsigned long __stdcall coffee_hlp_client_create_before_set_callback();
unsigned long __stdcall coffee_hlp_client_destory_after_stop(unsigned long n_client_index);
unsigned long __stdcall coffee_hlp_client_start_after_set_callback(unsigned long n_client_index,unsigned long b_tls);
unsigned long __stdcall coffee_hlp_client_stop_before_destory(unsigned long n_client_index);


unsigned long __stdcall coffee_hlp_client_echo(unsigned long n_client_index,const unsigned char* s_tx, unsigned long n_tx);

//n_show COFFEE_HLP_CLIENT_CTL_SHOW_SHOW or COFFEE_HLP_CLIENT_CTL_SHOW_HIDE
unsigned long __stdcall coffee_hlp_client_ctl_show(unsigned long n_client_index, unsigned long n_show);
unsigned long __stdcall coffee_hlp_client_get_device_list_a(unsigned long n_client_index, const char* s_filter);
unsigned long __stdcall coffee_hlp_client_get_device_list_w(unsigned long n_client_index, const wchar_t* s_filter);
unsigned long __stdcall coffee_hlp_client_open_a(unsigned long n_client_index, const char* s_device_path);
unsigned long __stdcall coffee_hlp_client_open_w(unsigned long n_client_index, const wchar_t* s_device_path);
unsigned long __stdcall coffee_hlp_client_close(unsigned long n_client_index, unsigned long n_device_index);
unsigned long __stdcall coffee_hlp_client_write(unsigned long n_client_index, unsigned long n_device_index, unsigned char c_out_id, const unsigned char* s_tx, unsigned long n_tx);
unsigned long __stdcall coffee_hlp_client_read(unsigned long n_client_index, unsigned long n_device_index, unsigned char c_in_id);
unsigned long __stdcall coffee_hlp_client_transmit(unsigned long n_client_index, unsigned long n_device_index, unsigned char c_in_id, unsigned char c_out_id, const unsigned char* s_tx, unsigned long n_tx);
unsigned long __stdcall coffee_hlp_client_cancel(unsigned long n_client_index, unsigned long n_device_index);

unsigned long __stdcall coffee_hlp_client_send_to_server(unsigned long n_client_index, const unsigned char *s_tx, unsigned long n_tx);

void __stdcall coffee_hlp_client_set_callbacks(unsigned long n_client_index, const type_cb_coffee_hlp_client_callbacks *p_cbs);
void __stdcall coffee_hlp_client_set_callback_resolve(unsigned long n_client_index, const type_cb_coffee_hlp_client_resolve cb, void *p_user );
void __stdcall coffee_hlp_client_set_callback_connect(unsigned long n_client_index, const type_cb_coffee_hlp_client_connect cb, void* p_user);
void __stdcall coffee_hlp_client_set_callback_handshake(unsigned long n_client_index, const type_cb_coffee_hlp_client_handshake cb, void* p_user);
void __stdcall coffee_hlp_client_set_callback_handshake_ssl(unsigned long n_client_index, const type_cb_coffee_hlp_client_handshake_ssl cb, void* p_user);
void __stdcall coffee_hlp_client_set_callback_read(unsigned long n_client_index, const type_cb_coffee_hlp_client_read cb, void* p_user);
void __stdcall coffee_hlp_client_set_callback_write(unsigned long n_client_index, const type_cb_coffee_hlp_client_write cb, void* p_user);
void __stdcall coffee_hlp_client_set_callback_close(unsigned long n_client_index, const type_cb_coffee_hlp_client_close cb, void* p_user);


#endif // __COFFEE_HLP_CLIENT__
```