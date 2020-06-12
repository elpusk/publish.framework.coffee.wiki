윈도우즈 서비스 형태의 프로그램으로 컴퓨터 부팅시 자동으로 실행되는 서비스이다.

이 서비스는 [[coffee_manager.exe]] 를 실행 시키거나 종료 시킬수 있다.

이 서비스는 주기적으로 [[coffee_manager.exe]] 실행 여부를 감시해서, [[coffee_manager.exe]] 가 강제 종료된 경우, 다시 실행 시킨다.



# 초기화 파일

이 프로세스는 실행시 초기화 과정에서

    * 릴리즈 버전에서는 "%ProgramData%\\elpusk\\00000006\\coffee_service\\coffee_service.xml" 파일을 읽어 초기화.
    

# 로그 파일 
    * 로그파일 저장 폴더는 "%ProgramData%\\elpusk\\00000006\\coffee_service\\log" 이다.
    * 생성되는 로그 파일의 이름은 MMDDHHmmss.txt 이다. 예를 들자면 2015년 3월 27일 18시 35분 28초에 이 프로세서가 실행되었고, 로그 생성이 허가 되었다면 로그 파일 이름은 "%ProgramData%\\elpusk\\00000006\\coffee_service\\log\\0327183528.txt" 가 된다.
    * 로그파일 폴더는 없으면 자동 생성한다.
    * 이 프로세스 실행시 자동으로 생성된지 7일이 경과 한 로그 파일은 삭제한다.
