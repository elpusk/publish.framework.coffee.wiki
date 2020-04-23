이 xml 파일은 coffee manager 에서 관리하는 디바이스를 열거한 파일로 [[coffee_manager.exe]] 가 실행하면서 읽어 들인다.


기본 값은 아래와 같다.

``` xml
<?xml version="1.0" encoding="utf-8"?>

<!--
  device filter for cofee manager
-->

<!--
using  in version 1.0
id is decimal from 1
type is "hid" or winusb
vid, pid is hex 4 digits
inf is decimal
-->
<device_filter
  version ="1.0"
  date="01112019">

  <device id ="1" type="hid" vid="134b" pid="0206" inf="1">
    lpu208d hybrid reader or lpu237 msr reader
  </device>
  
  <device id ="2" type="winusb" vid="0c03" pid="000a">
    eltek rf reader
  </device>

</device_filter>
```

필요한 장비가 있으면 device element 를 계속 추가 하면된다.

**id** attribute 중복되지 않게 1 부터 순차적으로 번호 부여, 필수 항목.

**type** attribute 는 "hid" 또는 "winusb" 만 지원한다. 필수 항목.

**vid** attribute 는 16진수 4자리로 소문자로 써야한다. 필수 항목.

**pid** attribute 는 16진수 4자리로 소문자로 써야한다. 선택 항목.

**inf** attribute 는 usb configuration 1의 interface 번호로 10 진수로 써야하고 0 또는 양수이다. 선택 항목.