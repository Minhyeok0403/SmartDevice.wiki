# 강의 내용 요약
## ADC(Analog-to-Digital Converter)
>ADC(아날로그-디지털 변환기)는 아날로그 신호(전압)를 디지털 값으로 변환하는 장치.<br>
 ESP32는 최대 18개의 ADC 입력 채널을 제공하며, 센서 데이터 측정, 신호 처리, 전압 감지 등 활용.

### ESP32의 ADC 특징
* ADC1: 8개 채널 (GPIO32-GPIO39)
    * ADC1 채널은 Wi-Fi 동작과 무관하게 사용 가능
* ADC2: 10개 채널 (GPIO0, 2, 4, 12-15, 25-27)
    * ADC2 채널은 Wi-Fi 사용 시 충돌이 발생할 수 있음
* 분해능(Resolution): 기본 12비트 (0~4095 값 출력, 설정 가능)
* 입력 전압 범위: 기본 0~3.3V (조정 가능)
* ADC2는 Wi-Fi와 동시에 사용할 경우 제한됨
* 노이즈 영향이 크므로 평균값 필터링 필요 

### ESP32에서 ADC 사용법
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

### ADC 활용 사례
1. <B>온도 센서 (LM35 등) 측정</B>
2. <B>조도 센서 (LDR)로 빛 감지</B>
3. <B>전위차계(가변 저항) 값 읽기</B>
4. <B>배터리 전압 모니터링</B>
5. <B>아날로그 마이크 신호 분석</B>

### 주의사항 및 결론
>입력 전압 범위가 3.3V를 초과하면 ESP32 손상 가능<br>
ADC는 노이즈 영향을 받으므로 필터링 기법 사용
ESP32 내부 ADC는 고정밀 측정이 필요할 경우 캘리브레이션이 필요함  

ESP32의 ADC 기능을 활용하면 다양한 센서 데이터를 수집할 수 있으며, ADC의 분해능을 적절히 설정하고, 노이즈 필터링을 적용하여 정확한 측정값을 얻는 것이 중요함

## DAC(Digital-to-Analog Converter)
## PWM(Pulse Width Modulation)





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