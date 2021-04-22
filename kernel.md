[[coffee_manager.exe]] 버전 1.8 부터 추가된 기능.
외부 컴퓨터 처럼 , coffee_manager 를 하나의 외부 컴퓨터라고 생각하고, 그 컴퓨터(coffee_manager)에 ssh로 연결해서 어떤 작업을 처리하는 것이라고 생각하면되다.
연결하는 외부 컴퓨터의 operation system 이 coffee_manager 의 kernel 인 것이다.
kernel 의 file system 은 [[coffee_manager.exe 가상 드라이브]] 가 root 되고, 보안 상의 이유로 다른 root 와 그 하위 폴더만 엑세스 가능하다.

현재  [[coffee_manager.exe]] 버전 1.8 의 kernel 이  처리 할 수 있는 명령은 아래와 같다.
( 이 명령은 [[coffee_manager.exe]]의 [[kernel operation]] 에세 data_field 값이 된다. )
1. kernel 버전 얻기
   -  "uname -a" 라고 전송.
   -  "coffee_manager 1.8" 이라고 응답.
