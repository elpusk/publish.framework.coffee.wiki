* [[service dll]] 기능의 dll.
* 엘퍼스크 주식회사에서 제작
* [[coffee_manager.exe]]가 [[service dll]]을 정상적으로 사용 할 수 있는지 검사하는 것이 목적.
* [[coffee_manager.exe]]가 dll 의 sd_execute() 함수를 호출하면,  pss_multistring_parameter 버퍼로 받은 데이타를 비동기적으로 1 초 후에 클라이언트에게 그대로 반환.