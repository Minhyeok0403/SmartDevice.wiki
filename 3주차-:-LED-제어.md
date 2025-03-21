# 💻강의 내용 요약💻

### GPIO

### 디지털 논리회로, 5V사용 이유

### 옴의 법칙

### 풀업, 풀 다운 저항

### 플로팅 현상

### PWM




***
# ⚙️실습 내용 및 과정⚙️
### 🔹 학습 목표
* ESP32에서 GPIO 핀을 설정하고 사용하는 방법을 이해한다.
* 디지털 출력 및 입력을 통해 LED 및 버튼을 제어하는 실습을 진행한다.
* 아날로그 출력(PWM) 및 입력(ADC)을 활용하여 LED 밝기를 조절하는 실습을 수행한다.

### ✅ GPIO 주요 사항
* 디지털 출력: HIGH(1) 또는 LOW(0) 신호를 출력할 수 있음.
* 디지털 입력: 버튼 등의 외부 신호를 읽을 수 있음.
* 아날로그 출력(PWM, DAC): PWM 방식으로 LED 밝기 또는 모터 속도를 제어할 수 있음.
* 아날로그 입력(ADC): 가변 저항 등의 아날로그 센서 값을 읽을 수 있음.

### ✅ ESP32 GPIO 핀 구조
* EN, VIN, 3V3, GND 핀 및 입력 전용 핀(34, 35, 36, 39) 제외하고 사용 가능.
* PWM 출력: GPIO 0-19, 21-23, 25-27, 32-33
* DAC 출력: GPIO 25, 26
* ADC 입력: GPIO 36-39 (ADC1), GPIO 0, 2, 4, 12-15, 25-27 (ADC2)

## 1. LED 제어
ESP32의 디지털 출력을 이용하여 LED를 켜고 끄는 실습 진행.   

<img src="https://github.com/user-attachments/assets/e733a15e-3f9e-436c-a3af-0642637bc256" width="800"/>   

🔹 회로 연결
* LED 모듈
  * S(신호): D4
  * VCC(전원): 3.3V
  * GND(접지): GND  

### ✨실습 코드✨
```
const int ledPin = 4; // D4 핀에 LED 연결

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH); // LED ON
  delay(1000);
  digitalWrite(ledPin, LOW);  // LED OFF
  delay(1000);
}
```
## 2. 버튼 제어 1
버튼 입력을 통해 LED를 제어하는 실습 진행.   

<img src="https://github.com/user-attachments/assets/2c41eee2-e69e-4a91-9627-331c25a528bd" width="800"/>

🔹 회로 연결
* LED 모듈
  * S: D4
  * VCC: 3.3V
  * GND: GND
* 버튼 모듈
  * S: D33
  * VCC: 3.3V
  * GND: GND   

### ✨실습 코드✨
```
const int ledPin = 4;
const int buttonPin = 33;
int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin);
  digitalWrite(ledPin, buttonState);
}
```
## 3. 버튼 제어 2
2. 버튼 제어 1 실습의 반대로 실행하도록 하는 버튼 제어를 하는 실습 진행.

<img src="https://github.com/user-attachments/assets/2c41eee2-e69e-4a91-9627-331c25a528bd" width="800"/>

🔹 회로 연결
* LED 모듈
  * S: D4
  * VCC: 3.3V
  * GND: GND
* 버튼 모듈
  * S: D33
  * VCC: 3.3V
  * GND: GND  

### ✨실습 코드✨
```
const int ledPin = 4;
const int buttonPin = 33;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  int buttonState = digitalRead(buttonPin); // 버튼 상태 읽기
  digitalWrite(ledPin, !buttonState); // 버튼 상태 반전하여 LED ON/OFF
}
```