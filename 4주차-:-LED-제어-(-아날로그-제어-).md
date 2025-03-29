# 강의 내용 요약
## 1. ADC(Analog-to-Digital Converter)
>ADC(아날로그-디지털 변환기)는 아날로그 신호(전압)를 디지털 값으로 변환하는 장치.<br>
 ESP32는 최대 18개의 ADC 입력 채널을 제공하며, 센서 데이터 측정, 신호 처리, 전압 감지 등 활용.

### 1) ESP32의 ADC 특징
* ADC1: 8개 채널 (GPIO32-GPIO39)
    * ADC1 채널은 Wi-Fi 동작과 무관하게 사용 가능
* ADC2: 10개 채널 (GPIO0, 2, 4, 12-15, 25-27)
    * ADC2 채널은 Wi-Fi 사용 시 충돌이 발생할 수 있음
* 분해능(Resolution): 기본 12비트 (0~4095 값 출력, 설정 가능)
* 입력 전압 범위: 기본 0~3.3V (조정 가능)
* ADC2는 Wi-Fi와 동시에 사용할 경우 제한됨
* 노이즈 영향이 크므로 평균값 필터링 필요 

### 2) ESP32에서 ADC 사용법
>ESP32에서는 `analogRead()` 함수를 사용하여 ADC 값을 읽을 수 있음<br>
보다 정밀한 설정을 위해 `analogReadResolution()` 및 `analogSetWidth()` 등의 함수를 활용

ADC 분해능 및 감도 조정
```
analogReadResolution(10); // 10비트 분해능 설정 (0~1023 범위)
analogSetWidth(12);       // ADC 너비 설정 (9~12비트 가능)
```

ADC 노이즈 필터링 (이동 평균 필터 적용)
```
#define SAMPLES 10
int readADC(int pin) {
    int sum = 0;
    for (int i = 0; i < SAMPLES; i++) {
        sum += analogRead(pin);
        delay(5); // 안정적인 측정
    }
    return sum // SAMPLES;
}
```

### 3) ADC 활용 사례
1. <B>온도 센서 (LM35 등) 측정</B>
2. <B>조도 센서 (LDR)로 빛 감지</B>
3. <B>전위차계(가변 저항) 값 읽기</B>
4. <B>배터리 전압 모니터링</B>
5. <B>아날로그 마이크 신호 분석</B>

### 4) 주의사항 및 결론
* 입력 전압 범위가 3.3V를 초과하면 ESP32 손상 가능
* ADC는 노이즈 영향을 받으므로 필터링 기법 사용
* ESP32 내부 ADC는 고정밀 측정이 필요할 경우 캘리브레이션이 필요함  

>ESP32의 ADC 기능을 활용하면 다양한 센서 데이터를 수집할 수 있으며, ADC의 분해능을 적절히 설정하고, 노이즈 필터링을 적용하여 정확한 측정값을 얻는 것이 중요함

## 2. DAC(Digital-to-Analog Converter)
>DAC(디지털-아날로그 변환기)는 디지털 데이터를 아날로그 신호(전압)로 변환하는 장치<br>
ESP32는 2개의 8비트 DAC 채널을 제공하며, 오디오 출력, 아날로그 신호 생성, 센서 캘리브레이션 등 활용

### 1) ESP32의 DAC 특징
* 내장 DAC 채널: 2개 (DAC1, DAC2)
* DAC1: GPIO25, DAC2: GPIO26
* 분해능: 8비트 (0 ~ 255 값 출력, 0V ~ 3.3V 범위)
* 출력 전압 범위: 0V ~ 3.3V (VDD에 따라 달라짐)
* 단순한 아날로그 신호 생성 가능 (파형 생성, 전압 제어)
* PWM 방식과 비교하여 출력이 부드러움

### 2) ESP32에서 DAC 사용법
>ESP32는 `dacWrite()` 함수를 통해 DAC 출력을 설정<br>

사인파 출력 (신호 생성)
```
#include <math.h>
#define DAC_PIN 25
void setup() {
}
void loop() {
    for (int i = 0; i < 360; i++) {
        int value = (sin(i * DEG_TO_RAD) * 127) + 128; // 사인파 값 생성 (0~255 범위)
        dacWrite(DAC_PIN, value);
        delay(5);
    }
}
```
<B>설명</B>
* 사인파 형태의 신호를 생성하여 부드러운 변화를 만듦
* 아날로그 신호를 출력하여 오디오 또는 센서 캘리브레이션 등에 활용

### 3) DAC 활용 사례
1. <B>오디오 신호 생성 (DAC + I2S 활용 가능)</B>
2. <B>정밀한 아날로그 전압 출력 (센서 캘리브레이션, 기준 전압)</B>
3. <B>파형 생성 (사인파, 삼각파, 정현파 등)</B>
4. <B>전압 기반 아날로그 신호 출력 (전기적 제어 시스템)</B>

### 4) 주의사항 및 결론
* ESP32의 DAC는 8비트 해상도로 제한됨 (고해상도 출력은 I2S-DAC 사용 고려)<br>
* 출력 전압 범위는 0V ~ 3.3V로 고정됨 (조정 불가)  

>ESP32의 DAC는 간단한 아날로그 신호 출력에 유용 단, 8비트 제한이 있어 고해상도 출력이 필요한 경우 I2S DAC 모듈을 사용하는 것이 더 적합

## 3. PWM(Pulse Width Modulation)
>PWM(펄스 폭 변조)은 디지털 신호를 사용하여 아날로그 출력처럼 보이도록 하는 기법<br>
ESP32는 최대 16채널의 PWM 출력을 지원하며, 주로 LED 밝기 조절, 모터 속도 제어, 오디오 신호 생성 등 활용

### 1) ESP32의 PWM 특징
* LEDC(Low-Energy Digital Controller) 모듈 사용
* 최대 16채널 지원 (독립적인 16개의 PWM 출력 가능)
* 분해능 조정 가능 (1~16비트) (기본 8비트 사용, 256단계 조절 가능)
* 주파수 범위: 1Hz ~ 40MHz
* 가변 듀티 사이클 (0~100%)
* 모든 GPIO 핀에서 PWM 출력 가능 (단, GPIO34~39는 입력 전용)

### 2) PWM 신호 개념
>PWM 신호는 일정한 주기로 ON/OFF를 반복하는 디지털 신호로 Duty Cycle에 따라 평균 출력 전압이 결정

* 주기(Period): 한 사이클의 총 시간
* 주파수(Frequency): 초당 반복 횟수
* 듀티 사이클(Duty Cycle, %): ON 상태 비율
    * 0%: 항상 OFF (출력 0V)
    * 50%: ON/OFF 동일 (출력 평균값 50%)
    * 100%: 항상 ON (출력 최대)
<img src = "https://github.com/user-attachments/assets/bb052c04-c64d-4a6e-9b4b-477ae3285fd2" width = "500">
<img src = "https://github.com/user-attachments/assets/4ebd1122-30bf-4578-9cc4-a34b1a342668" width = "500">
<img src = "https://github.com/user-attachments/assets/73f609ac-47f5-481d-bf68-aedd3b60013b" width = "500"><br>

### 3) ESP32에서 PWM 설정 방법
>ESP32의 PWM 기능은 LEDC(Low-Energy Digital Controller) 모듈을 사용하여 설정

PWM 설정 파라미터
* 채널 번호 : 0~15 (총 16개 PWM 채널)
* 주파수 : 1Hz ~ 40MHz
* 분해능 : 1~16비트 (기본 8비트 = 256단계)
* 듀티 사이클 : 0~100%
* 출력 핀 : 출력할 GPIO 지정
* 타이머 설정: LEDC 타이머를 사용하여 주파수 및 분해능 설정

모터 속도 제어 (PWM 활용)
```
#define MOTOR_PIN 18
#define PWM_CHANNEL 1
#define PWM_FREQUENCY 1000
#define PWM_RESOLUTION 10 // 10비트 (0~1023)

void setup() {
    ledcSetup(PWM_CHANNEL, PWM_FREQUENCY, PWM_RESOLUTION);
    ledcAttachPin(MOTOR_PIN, PWM_CHANNEL);
}

void loop() {
    for (int speed = 0; speed <= 1023; speed += 10) {
        ledcWrite(PWM_CHANNEL, speed);
        delay(50);
    }
    for (int speed = 1023; speed >= 0; speed -= 10) {
        ledcWrite(PWM_CHANNEL, speed);
        delay(50);
    }
}
```
설명
* `ledcSetup()`을 이용해 주파수를 1000Hz, 분해능을 10비트(1024단계)로 설정
* 듀티 사이클을 변경하여 모터 속도를 조절
* `ledcWrite()`를 사용해 모터 속도를 점진적으로 증가/감소

### 4) PWM 활용 사례
1. LED 밝기 조절 - LED의 밝기를 부드럽게 변경
2. 모터 속도 제어 - 듀티 사이클을 조절하여 DC 모터의 속도를 제어
3. 부저 사운드 생성 - 주파수를 변경하여 다양한 음을 생성
4. 서보 모터 제어 - PWM을 사용하여 각도를 조절

### 5) 주의사항 및 결론
* PWM 주파수 선택 시, 모터나 LED의 특성에 맞게 조정해야 함
* Wi-Fi 사용 시 ADC2 핀과 PWM 간 충돌 가능성이 있음

>ESP32의 PWM 기능은 LED 제어, 모터 제어, 오디오 출력 등 다양한 응용이 가능하며, 최대 16채널을 독립적으로 제어할 수 있어 다채널 PWM이 필요한 프로젝트에서 매우 유용


## DAC와 PWM 비교
항목 | DAC (Digital-to-Analog Converter) | PWM (Pulse Width Modulation)
-- | -- | --
출력 방식 | 순수 아날로그 전압 출력 | 고속 ON/OFF로 평균 전압 생성
해상도 | 8비트 (0~255 단계) | 최대 16비트 (0~65535 단계)
주파수 제한 | 제한 없음 | 1Hz ~ 40MHz 가능
신호 품질 | 부드러운 아날로그 신호 | 고주파 성분 포함 (필터 필요)
전압 범위 | 0V ~ 3.3V | 0V ~ VDD (평균 전압)
사용 예 | 오디오 출력, 정밀 신호 생성 | 모터 속도 제어, LED 밝기 조절
필터 필요 여부 | 불필요 | 저역통과 필터 필요

🔹 사용 추천:

* DAC 사용 → 부드러운 아날로그 출력이 필요한 경우 (오디오, 정밀 전압 조절)
* PWM 사용 → 스위칭 방식이 효율적인 경우 (모터, LED 제어)

>PWM은 모터 및 LED 제어 등 빠른 ON/OFF 전환이 필요한 경우 더 효율적<br>
DAC는 간단한 아날로그 신호 출력에 유용하며, PWM보다 부드러운 신호를 생성<br>
프로젝트 목적에 맞게 DAC과 PWM을 적절히 선택하여 활용하는 것이 중요

# 실습 내용 및 과정
> 아날로그 출력(PWM) 및 입력(ADC)을 활용하여 LED 밝기를 조절하는 실습 수행
## PWM 실습
> PWM 출력을 이용하여 LED 밝기를 조절하는 실습.

### 🔹 회로 연결
* LED 모듈
    * S: D4
    * VCC: 3.3V
    * GND: GND  

<img src="https://github.com/user-attachments/assets/da18ed5b-d2ac-43c9-a141-bb639925f76b" width="800"/><br>

```
const int ledPin = 4;
int brightness = 0;

void setup() {
  ledcAttach(4, 5000, 8);
}

void loop() {
  for (brightness = 0; brightness <= 255; brightness++) {
    ledcWrite(ledPin, brightness);
    delay(10);
  }
  for (brightness = 255; brightness >= 0; brightness--) {
    ledcWrite(ledPin, brightness);
    delay(10);
  }
}
```
### 실습 결과
https://github.com/user-attachments/assets/dd99a5c0-f195-4934-ad4d-25c46450ed1b
## 가변 저항 실습

> 가변 저항 값 입력을 이용하여 LED 밝기를 조절하는 실습.

### 🔹 회로 연결
* LED 모듈
    * S: D4
    * VCC: 3.3V
    * GND: GND
* 가변 저항 모듈
    * S: D34
    * VCC: 3.3V
    * GND: GND  

<img src="https://github.com/user-attachments/assets/bff62f7d-f9f8-474e-a9e9-4b6fcbafd44a" width = "800" > <br> 

```
const int potPin = 34;     // 가변저항이 연결된 핀
const int ledPin = 4;      // LED가 연결된 핀

void setup() {
  // PWM 채널 설정 및 핀 연결
  ledcAttach(4, 5000, 8);
}

void loop() {
  int potValue = analogRead(potPin);                 // 가변저항 값 읽기 (0~4095)
  int brightness = map(potValue, 0, 4095, 0, 255);   // 0~255로 매핑
  ledcWrite(ledPin, brightness);                     // LED 밝기 설정
  delay(10);
}
```
### 실습 결과

https://github.com/user-attachments/assets/b1a72166-8038-459e-bbea-1e7c45d61db4





## 실습 이후
* ESP32의 보드매니저가 2.X 버전에서 3.X 버전으로 업데이트 되면서 함수의 동작이 바뀌고, 이전에 사용하던 함수와 다르게 변경되었다는 사실을 알게됨. 
* <B> 변경 사항 </B><br>
<br>
<B> 버전 (2.x.x) </B><br>

```
ledcSetup(channel, freq, resolution);
ledcAttachPin(pin, channel);
ledcWrite(channel, value);
```

* `ledcSetup(channel, freq, resolution);`, `ledcAttachPin(pin, channel);` 두 함수를 통해 PWM 채널을 설정하고 핀에 할당했음.
* `ledcWrite(channel, value);` 채널을 통해 PWM을 출력함.<br>
<br>
<B> 버전 (3.x.x) </B><br>

```
ledcAttach(pin, freq, resolution);
ledcWrite(pin, value); 
```

* 이전 버전에서 두 함수를 통해 채널을 설정하고 핀에 할당하던 것을 `ledcAttach(pin, freq, resolution);`의 단일 함수를 사용해 핀에 주파수와 해상도를 직접 설정.(내부적으로 채널이 자동 할당)
* `ledcWrite(pin, value)`으로 채널을 통해서가 아닌 바로 핀에 출력함.

>이처럼 보드매니저가 업데이트 되면서 예제코드에 대한 정보가 변화하면서 실습에서 오류가 발생했음. 또한, ESP32 보드매니저 3.x는 더 간단한 코드 작성과 채널 관리 없이 핀 단위로 PWM을 제어 하려는 목적을 가지고 API를 변화 시켰다는 것을 알게됨.