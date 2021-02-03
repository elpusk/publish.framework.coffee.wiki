이 프로세스는 [[coffee_manager.exe]]에 의해 실행되는 프로그램이다.

x86 용으로 만들어진 것만 사용된다.

# 기능
* 장비의 펨웨어를 업데이트하는 기능을 담당.

# 동작 방식
* [[coffee_manager.exe]] 가 environment variable 에 cm_bl_x_dll_path 라는 키에, 사용할 dll 이름을 값으로 설정.(cm_bl_x.dll 형식의 이름, dll 위치는 고정이므로 dll 파일명과 확장자만 )
* [[coffee_manager.exe]] 가 environment variable 에 cm_bl_x_device_path 라는 키에, 펨웨어 업데이트 할 장비의 path를 값으로 설정.
* [[coffee_manager.exe]] 가 environment variable 에 cm_bl_x_rom_path 라는 키에, 펨웨어가 저장되어 있는 롬파일의 절대 path를 값으로 설정.
* [[coffee_manager.exe]] 가 environment variable 에 cm_bl_x_device_name 이라는 키에, 업데이트 할 장비의 모델명 설정.
* [[coffee_manager.exe]] 가 environment variable 에 cm_bl_x_device_version 이라는 키에, 롬파일 상에 있는 펨웨어의 인덱스 값 설정.( 형식은 a.b.c.d 의 문자열)
* [[coffee_manager.exe]] 가 environment variable 에cm_bl_x_hide 라는 키에, true 또는 false 라는 값으로 설정.( true - 진행 상황 화면 표시, false - 진행 상황 화면 미표시 )
* [[coffee_manager.exe]] 가 위애서 설정한 environment variable를 가지고, [[cm_boot_manager.exe]] 를 실행.
* [[cm_boot_manager.exe]] 는 cm_bl_x_dll_path 에 설정된 dll 를 바인딩.
* [[cm_boot_manager.exe]] 상기 설정 값을 가지고 펨웨어를 업데이트.

