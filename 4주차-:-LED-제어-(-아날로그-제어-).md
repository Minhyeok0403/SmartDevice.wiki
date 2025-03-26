# 강의 내용 요약
## ESP32 ADC 강의 자료
## DAC(Digital-to-Analog Converter) 개요
## PWM(Pulse Width Modulation) 개요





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