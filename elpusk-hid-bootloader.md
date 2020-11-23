**elpusk hid bootloader specification**

이 문서는 [LPC1343](https://www.nxp.com/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc1300-cortex-m3/32kb-flash-8kb-sram-usb-device:LPC1343FHN33) 마이크로 컨트롤러를 사용한 LPU237, LPU-207 와 LPU-208D에 적용된 부트로더의 프로토콜에 대해 기술한다.

# 기본사항

- name – elpusk hid bootloader( 이하 ehboot )
- interface – USB HID Vendor defined
- identification – VID : 0x134b, PID : 0x0243, interface : 0
- ut report – 1개, 64 바이트 고정 크기 배열.
- in report – 1개, 64 바이트 고정 크기 배열
- [LPC1343](https://www.nxp.com/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc1300-cortex-m3/32kb-flash-8kb-sram-usb-device:LPC1343FHN33) 마이크로 컨트롤러에서 한 sector 의 크기가 4K bytes 이고, 총 크기는 32Kbytes 이다. 그 중
  - 0 번 sector bootloader.( ehboot )
  - 1~6 sector application.
  - 7 sector application의 저장 장치로 사용

# 프로토콜

in/out report 형태가 64바이트 고정 크기이므로 64바이트 보다 작은 크기의 데이터는 0으로 padding 해서 64바이트에 맞추어서 송수신.

## 기본구조 – 64바이트 크기의 송수신 packet 의 구조.

## 명령형식- PC에서 장비로 보내는 out report 구조.

| 심볼 | offset | size | 설명 |
| --- | --- | --- | --- |
| cCmd | 0 | 1 | 명령 코드( write = 10 , read = 20 , erase = 30, run = 40 ) |
| sTag[5] | 1 | 5 | 부가 파라메터, union 구조체.wPara 또는 dwPara 도 이 필드. |
| wChain | 6 | 2 | 0 부터 시작하는 값으로, 큰 하나의 데이터를 다수의 작은 packet 으로 나누는데 사용. |
| wLen | 8 | 2 | 데이터 필드의 총 길이.이 필드 까지가 헤더, 즉 헤더크기는 10 바이트. |
| sData | 10 | 0~65535 | 데이터 필드 |

예) 100 바이트 짜리 데이터 필드 값을 갖는 sector2 에 대한 write 명령을 전송하기 위해서는 두개의 packet으로 보내야하는데, 아래와 같다

{ cCmd, dwPara, wChain, wLen, sData }

packet0 : { 10, 2, 0, 100, 첫 64-10 바이트 크기의 write 데이터 }

packet1 : { 10, 2, 1, 100, 마지막 100 – (64-10) 바이트 크기의 write 데이터 }

이렇게 두개의 packet 을 연속으로 보내고, 응답을 받는다.

## 응답형식 – 장비에서 PC 보내는 in report 구조.

| 심볼 | offset | size | 설명 |
| --- | --- | --- | --- |
| cReplay | 0 | 1 | 응답코드이 응답을 발생 시킨 명령 코드와 동일.( write = 10 , read = 20 , erase = 30, run = 40 ) |
| cResult | 1 | 1 | 처리 결과 코드( 0 – 처리 성공, 0xff – 처리 실패 ) |
| sTag[4] | 2 | 4 | 부가 파라메터. |
| wChain | 6 | 2 | 0 부터 시작하는 값으로, 큰 하나의 데이터를 다수의 작은 packet 으로 나누는데 사용. |
| wLen | 8 | 2 | 데이터 필드의 총 길이.이 필드 까지가 헤더, 즉 헤더크기는 10 바이트. |
| sData | 10 | 0~65535 | 데이터 필드 |

# 명령

## erase sector – 하나의 섹터를 지움.

### 명령 형태

{ cCmd, dwPara, wChain, wLen } = { 30, 삭제 할 sector number, 0, 0 }

### 응답 형태.

[cReplay, cResult, sTag, wChain, wLen]

삭제 성공한 경우 [30, 0, 0, 0, 0]

삭제 실패한 경우 [30, 0xff, 0, 0, 0]

### 예시

전체 삭제의 경우 아래와 같이 전송한다.

{ cCmd, dwPara, wChain, wLen, sData } 보내고, [cReplay, cResult, sTag, wChain, wLen, sData] 받기.

{ 30, 1, 0, 0 } 보내고 [30, 0, 0, 0, 0] 받기. – 1 번 sector 삭제.

{ 30, 2, 0, 0 } 보내고 [30, 0, 0, 0, 0] 받기. – 2 번 sector 삭제.

{ 30, 3, 0, 0 } 보내고 [30, 0, 0, 0, 0] 받기. – 3 번 sector 삭제.

{ 30, 4, 0, 0 } 보내고 [30, 0, 0, 0, 0] 받기. – 4 번 sector 삭제.

{ 30, 5, 0, 0 } 보내고 [30, 0, 0, 0, 0] 받기. – 5 번 sector 삭제.

{ 30, 6, 0, 0 } 보내고 [30, 0, 0, 0, 0] 받기. – 6 번 sector 삭제.

7 번 sector 는 application 에서 사용하므로 ehboot 에서는 무시.

## write sector – 하나의 섹터에 데이터 저장. ehboot 는 내부적으로 저장 후, 읽어 저장된 데이터가 올바른지 확인 하므로 별도의 verify 명령이 없음.

### 명령 형태.

{ cCmd, dwPara, wChain, wLen, sData } = { 10, 데이터를 저장 할 sector number, 하나의 데이타가 나누어졌다는 것을 알리기 위한 체인 번호, 보낼 총 데이터 길이, 1~64바이트의 데이터 }

### 응답 형태.

[cReplay, cResult, sTag, wChain, wLen]

삭제 성공한 경우 [10, 0, 0, 0, 0]

삭제 실패한 경우 [10, 0xff, 0, 0, 0]

### 예시

sector 5번에 어떤 데이터를 기록 할 경우 sector 하나의 크기가 4096바이트 이므로, 아래와 같이 전송한다.

{ cCmd, dwPara, wChain, wLen, sData } 보내고, [cReplay, cResult, sTag, wChain, wLen, sData] 받기.

(10, 5, 0, 4096, 54바이트 크기 데이터 ) 보내고, (10, 5, 1, 4096, 54바이트 크기 데이터 ) 보내고,

(10, 5, 2, 4096, 54바이트 크기 데이터 ) 보내고, ……. (10, 5, 74, 4096, 54바이트 크기 데이터 ) 보내고,

(10, 5, 75, 4096, 46바이트 크기 데이터 ) 보내고, [10, 0, 0, 0, 0] 을 받는다.

## run application – 펌웨어 프로그램 실행.

이 명령를 받은 장비는 응답값을 보내지 않고, ehboot 를 PC에서 제거하고, 펌웨어를 실행 시킨다.

### 명령 형태.

{ cCmd, dwPara, wChain, wLen } = { 40, 0, 0, 0 }

### 응답 형태.

없음.