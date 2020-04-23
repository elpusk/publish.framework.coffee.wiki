콘솔 프로그램으로 사용 가능한 명령줄 옵션은

  -  **/certificate** 옵션을 주어 실행 하면 아래 기능을 수행한다.
    - 자체 서명 root CA 인증서 발급 및 설치.
    - 자체 서명 root CA 인증서로 인증되는 security websocket 통신시 필요한 서버 인증서 및 개인키 발급 및 저장 기능.
  - **/remove** 옵션을 주어 실행 하면 아래 기능을 수행한다.
    - 윈도우즈 인증서 저장소에 저장되어 있는  root CA 인증서 중, common name(CN)이 "coffee-server-root-ca" 인 인중서를 찾아 제거 한다.
  - **/removeall** 옵션을 주어 실행 하면 아래 기능을 수행한다.
    - 로그를 포함해서 [[coffee_config.exe]] 와 관련된 모든 데이타를 삭제.
    - 로그를 포함해서 [[coffee_manager.exe]] 와 관련된 모든 데이타를 삭제.
    - 로그를 포함해서 [[coffee_service.exe]] 와 관련된 모든 데이타를 삭제.
    - "coffee_config", "coffee_manager", "coffee_service" 폴더 삭제후 "%ProgramData%\Elpusk\00000006" 폴더가 비면 "00000006" 폴더도 삭제.
    - "00000006" 폴더도 삭제 후, "%ProgramData%\Elpusk" 폴더가 비면, "Elpusk" 폴더도 삭제.


**기타 사용 용도**

  - 설치파일에서 설치가 완료 되면, 설치관리자는 이 프로그램을 **/certificate** 옵션으로 실행 시킨다.
  - 설치파일에서 프로그램 제거시, 서비스 언인스톨 후, 이 프로그램을 **/remove** 옵션으로 실행 시킨다.
  - 설치파일에서 프로그램 제거시, 이 프로그램을 **/remove** 옵션으로 실행 시킨 후, 이 프로그램을 **/removeall** 옵션으로 다시 실행 시킨다.
  - 사용 중 인증서에 문제가 생기면, 이 프로그램으로 기존 인증서를 모두 제거하고, 새로 설치 할 수 있다.




**인증서 생성 위치**

1.  서버인증서 파일은
    * 릴리즈버전에서 는 "%ProgramData%/elpusk/00000006/coffee_manager/data/server/coffee_server.crt" 에 생성된다.
    * 디버그버전에서 는 "..\\ProgramData\\elpusk\\00000006\\coffee_manager\\data\\server\\coffee_server.crt" 에 생성된다.
2.  서보인증서 개인키 파일은 
    * 릴리즈버전에서 는 "%ProgramData%/elpusk/00000006/coffee_manager/data/server/coffee_server.key" 에 생성된다.
    * 디버그버전에서 는 "..\\ProgramData\\elpusk\\00000006\\coffee_manager\\data\\server\\coffee_server.key" 에 생성


**로그 파일**

    * 로그파일 저장 폴더는 "%ProgramData%\\elpusk\\00000006\\coffee_config\\log" 이다.
    * 생성되는 로그 파일의 이름은 MMDDHHmmss.txt 이다. 예를 들자면 2015년 3월 27일 18시 35분 28초에 이 프로세서가 실행되었고, 로그 생성이 허가 되었다면 로그 파일 이름은 "%ProgramData%\\elpusk\\00000006\\coffee_config\\log\\0327183528.txt" 가 된다.
    * 로그파일 폴더는 없으면 자동 생성한다.
    * 이 프로세스 실행시 자동으로 생성된지 7일이 경과 한 로그 파일은 삭제한다. ( 아직 7일이 경과 확인 못함 )



**문제점.**

1. 윈도우즈 인증서 저장소에 저장한 자체 서명한 CA 인증서를 FireFox 72.0.2 에서 검사해 보니 인식하지 못하고, SSL 연결을 실패한다. 구글링 하니까. FireFox 설정 아래와 같이 변경 하면(https://wiki.mozilla.org/CA/AddRootToFirefox)

//about : config에서 " security.enterprise_roots.enabled "환경 설정을 true 로 설정//하면 Windows 및 MacOS 에서 FireFox가 system 인증서 저장소를 검사해서 자체 서명한 CA 인증서를 인증한다. 그런데 기본값이 false 이므로, 사람 손이 가야 한다. 프로그램적으로 FireFox 에 설치하는 방법이 필요 할 듯 하다.


2. 생성되는 서버 인증서와 개인키 파일이 그대로 노출된다. 이 것을 피하기 위해서, [[coffee_manager.exe]] 실행시, 기존 root ca 인증서 삭제, 새로운 root ca 인증서 생성 및 저장, 서버 인증서 및 개인키 파일 생성을 고려 해 볼 수 있다. 또한 저장되는 서버 인증서와 개인키 파일을 암호화하는 것도 고려 해 볼 수 있다.


