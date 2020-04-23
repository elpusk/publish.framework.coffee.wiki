이 파일은 [[coffee_service.exe]] 가 실행 될때 필요한 설정값을 저장 하고 있다.

 형식은 아래와 같다.

``` xml

<?xml version="1.0" encoding="utf-8"?>

<system
  version="1.0"
  >
  <discription>
  start or stop a coffee_manager.exe
  </discription>

  <action
    name ="coffee_service"
    process_check_interval_sec="10"
    >
    system parameters
  </action>
  <manager
    command_line="%ProgramFiles%\elpusk\00000006\coffee_manager\bin\coffee_manager.exe"
    working_directory= "%ProgramFiles%\elpusk\00000006\coffee_manager\bin\" 
    pause_start= "1000"
    pause_end= "1000 "
    user_interface = "yes"
    restart = "yes"
    user_name = ""
    domain = ""
    password =""
    >
    coffee_manager.exe information.
  </manager>
</system>

```
 
