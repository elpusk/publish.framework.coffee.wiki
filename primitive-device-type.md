usb 장비를 종류를 정의 한 것으로

현재 
1. HID 드라이버를 사용하는 hid 장비
2. winusb 드라이버를 사용하는 usb 장비

두 가지가 정의 되어 있다.

이 장비들은 client 간 공용 사용이 금지되어 있어, 하나의 client 가 사용 중이면, 다른 client 는 그 장비를 사용 할 수 없다.

[[composite device type]] 장비라도 하나의 client가 primitive device type 장비 path를 이용하여 장비를 사용하면, 다른 client은 이 장비를 사용 할 수 없다.(open error).