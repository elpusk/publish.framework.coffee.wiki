PC에서 하나의 장비로 인식하지만, 내부적으로 독립된 기능을 가진 sub component 가 있는 장비로 정의 한다.

1. 현재는 "lpu200" 이라는 장비만 정의 되어 있음.
2. 각 sub component 는 독립된 이름을 갖음. 현재는 "msr", "scr0", "ibutton", "switch0" 만 정의됨.
3. 각 sub component 는 하나의 client 에서 하나의 장비 처럼 독점 사용 가능.(공유 불가)
4. 이 type의 장비를 하나의 client 가 [[primitive device type]]으로 사용하면, 다른 client 는 [[primitive device type]] 또는 composite device type 으로 사용 할 수 없다.(open error)
 