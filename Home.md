Welcome to the publish.framework.coffee wiki!

# coffee manager(v1.x)
[무료로 최신 버전 받기](https://github.com/elpusk/publish.framework.coffee)

이 프로젝트는 security websocket protocol 를 이용하여 사용자 정의 USB 장비와 통신하는 플랫폼 구현이 목적입니다.

coffee manager 는 x86 용으로만 만들어 질 것입니다.

# 배포 버전에서 설치되는 파일은
* 실행 파일 - [[coffee_manager.exe]], [[coffee_service.exe]], [[coffee_config.exe]] , [[coffee_control.exe]],[[cm_boot_manager.exe]]
* 라이브러이 파일 - [[coffee_hlp_cert.dll]], [[coffee_hlp_client.dll]], [[tg_lpu237_dll.dll]], [[cf_bl_elpusk_hid.dll]], [[tg_lpu237_fw.dll]], [[tg_rom.dll]], [[cm_bl_hid_elpusk.dll]]
* [[service dll]] 파일 - [[sd_helloworld.dll]]
* 초기화 파일 - [[coffee_manager.xml]], [[coffee_service.xml]]
* 인증서 관련 파일 - [[coffee_server.crt]], [[coffee_server.key]]
* 데이타 파일 - [[device.xml]]

![coffee framework 구성도](https://github.com/elpusk/publish.framework.coffee/blob/master/img/coffee_manager.jpg)

# 인스톨되면 폴더 구조는 아래와 같습니다.
* %ProgramData%/elpusk/00000006/coffee_control/log
  * [[coffee_control.exe]] 로그 파일 저장.
* %ProgramData%/elpusk/00000006/coffee_config/log
  * [[coffee_config.exe]] 로그 파일 저장.
* %ProgramData%/elpusk/00000006/coffee_manager/
  * [[coffee_manager.xml]] : [[coffee_manager.exe]] 초기화 파일.
* ~%ProgramData%/elpusk/00000006/coffee_manager/service/~ (v1.8 부터)
  * ~엘퍼스크 외에서 개발된 32비트 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리) 파일들이 저장되는 곳으로 이 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리) 은 coffee_manager 의 [[kernel]]에 의해 사용자에게 특정 기능을 제공.~
* %ProgramData%/elpusk/00000006/coffee_manager/data/server/
  * [[coffee_server.crt]] : 서버([[coffee_manager.exe]]) 의 인증서.
  * [[coffee_server.key]] : 서버([[coffee_manager.exe]]) 의 개인키 파일.
* %ProgramData%/elpusk/00000006/coffee_manager/data/filter/
  * [[device.xml]] : [[coffee_manager.exe]]에서 사용하는 로컬 장비 필터 정의 파일.
* %ProgramData%/elpusk/00000006/coffee_manager/root/
  * [[coffee_manager.exe]]의 virtual drive 의 root 폴더.
* %ProgramData%/elpusk/00000006/coffee_manager/root/temp/
  * [[coffee_manager.exe]]에서 사용 하는 임시 폴더.
* %ProgramData%/elpusk/00000006/coffee_manager/log
  * [[coffee_manager.exe]] 로그 파일 저장.
* %ProgramData%/elpusk/00000006/coffee_service/
  * [[coffee_service.xml]] : [[coffee_service.exe]] 초기화 파일.
* %ProgramData%/elpusk/00000006/coffee_service/log
  * [[coffee_service.exe]] 로그 파일 저장.
* %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/bin/
  * [[coffee_manager.exe]] : 서버 및 장비 관리자 파일.
  * [[coffee_control.exe]] : [[coffee_manager.exe]] 설정 유틸리티.
  * [[coffee_config.exe]] : 플랫폼 설치, 제거시 사용하는 유틸리티.
  * [[coffee_service.exe]] : [[coffee_manager.exe]] 의 실행 상태를 관리하는 서비스 프로그램.
  * [[cm_boot_manager.exe]] : [[independent bootloader request]] 관련 명령을 처리하는 프로그램.
* ~%ProgramFiles(x86)%/elpusk/00000006/coffee_manager/service/~ (v1.8 부터)
  * ~엘퍼스크에서 개발된 32비트 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리) 파일들이 저장되는 곳으로 이 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리) 은 coffee_manager 의 [[kernel]]에 의해 사용자에게 특정 기능을 제공.~
  * ~[[sd_helloworld.dll]] : [[service dll]] 동작을 확인하기 위해 만들어진 테스트용 [[service dll]].~
* %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/dll/x86 : 32비트 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리)만
  * [[coffee_hlp_client.dll]] : [[coffee_control.exe]] 에서 사용하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리).
  * [[coffee_hlp_cert.dll]] : [[coffee_config.exe]] 에서 사용하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리).
  * [[tg_rom.dll]] : [[tg_lpu237_fw.dll]] 에서 사용하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리) 로 rom 파일을 편하게 사용 할 수 있는 함수를 지원.
  * [[tg_lpu237_dll.dll]] : 기존 [[tg_lpu237_dll.dll]] 을 coffee manager 기반에서 사용 할 수 있도록 수정한 lpu237 장비를 위한 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리). 
  * [[tg_lpu237_fw.dll]] : lpu237 bootloader를 사용 할 수 있는 [[native dll]]. 내부적으로 [[tg_rom.dll]]를 바인딩해서 사용함.
  * [[cf_bl_elpusk_hid.dll]] : [[tg_lpu237_fw.dll]] 를 [[coffee_manager.exe]]가 사용 할 수 있도록 해주는 bridge [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리). 
  * [[cm_bl_hid_elpusk.dll]] : coffee manager 가 사용하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리).
* %ProgramFiles(x86)%/elpusk/00000006/coffee_manager/dll/x64 : 64비트 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리)만
   * [[coffee_hlp_client.dll]] : [[coffee_control.exe]] 에서 사용하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리).
   * [[coffee_hlp_cert.dll]] : [[coffee_config.exe]] 에서 사용하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리).
   * [[tg_rom.dll]] : rom 파일을 편하게 사용 할 수 있는 함수를 지원하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리).
   * [[tg_lpu237_dll.dll]] : 기존 [[tg_lpu237_dll.dll]] 을 coffee manager 기반에서 사용 할 수 있도록 수정한 lpu237 장비를 위한 라이브러리. 
* %ProgramData%/elpusk/00000006/cm_boot_manager/log
   * [[cm_boot_manager.exe]] 로그 파일 저장.


# 문제점
* [firefox](https://ko.wikipedia.org/wiki/모질라_파이어폭스) 에서 사용 하려면, [firefox](https://ko.wikipedia.org/wiki/모질라_파이어폭스) 설정을 변경해야 함. [[coffee_config.exe]] 의 문제점을 보세요.

# 현재 기능
* USB HID 장비로 vendor defined  장비만 인식함.
* ws 로 connect, disconnect, get device list, open close, send, receive, transmit, cancel 사용 가능.
* wss 로 connect, disconnect, get device list, open close, send, receive, transmit, cancel 사용 가능.
* 인스톨시 self-signed root ca 인증서 자동 발급 후, 자동 등록 가능.
* [[coffee_manager.exe 가상 드라이브]]에서 파일 생성, 열기, 닫기, 저장, 삭제, 추가를 할 수 있다. 디렉토리 개념은 지원하지 않는다.