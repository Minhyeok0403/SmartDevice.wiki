# 💻강의 내용 요약💻

## 1. GPIO의 기본 구조
> GPIO는 기본적으로 두 가지 상태로 동작할 수 있다.

* 입력 (Input): 외부 장치(예: 버튼, 센서)로부터 신호 받음.
* 출력 (Output): 외부 장치(예: LED, 모터, 스피커)로 신호 출력.


## 2. GPIO의 특성
#### 1) 디지털 입출력 - GPIO는 디지털 신호만 처리할 수 있음. 
   - 즉, HIGH (1) 또는 LOW (0) 두 가지 상태, 이러한 디지털 신호는 보통 0V(LOW) 또는 3.3V/5V(HIGH)의 전압 레벨을 갖는다.

#### 2) 디지털 및 아날로그 신호 처리   
GPIO 핀은 기본적으로 디지털 신호를 다룸.  
그러나 일부 핀은 아날로그 신호를 처리할 수 있는 기능도 있다. 예를 들어, ESP32는 일부 GPIO 핀에서 아날로그 신호를 입력받거나, PWM(Pulse Width Modulation)을 출력할 수 있다.  

#### 3) 디지털 논리 회로에서 5V를 사용하는 이유
   * 5V는 TTL 기반 논리 회로에서 안정적인 동작을 위해 표준화되었고, 산업에서 널리 사용됨.
   * 전압이 높을수록 노이즈 마진이 커지고 신호 안정성이 향상되지만, 전력 소모가 증가하는 단점도 있음.
>    최근 저전력 소비를 위한 3.3V 및 1.8V 논리 회로로 전환되고 있지만, 일부 산업 및 레거시 시스템에서는 여전히 5V 표준을 유지하고 있다.

#### 4) 옴의 법칙과 저항의 역할
* 옴의 법칙은 전기 회로에서 전압(Voltage, V), 전류(Current, I), 저항(Resistance, R) 사이의 관계를 설명하는 기본적인 법칙.
> V = I × R 공식을 이용하여 간단한 계산이 가능.
* 저항(Resistor)은 전류의 흐름을 방해하는 요소로, 회로에서 전류의 양을 조절하고 전기 에너지를 소모하거나 조절하는 역할.
    * 저항은 전류를 조절하고 전압을 분배하는 역할.
    * LED의 전압 및 전류 특성을 기반으로 적절한 저항값을 계산할 수 있음.
    * 저항이 견딜 수 있는 전력 용량을 고려하여 적절한 규격을 선택.

#### 5) 풀업(Pull-up) 및 풀다운(Pull-down) 저항   
* 풀업 저항(Pull-up Resistor) : 입력 핀이 기본적으로 HIGH 상태로 유지. 버튼을 눌렀을 때 핀의 상태가 LOW로 변함.
* 풀다운 저항(Pull-down Resistor) : 입력 핀이 기본적으로 LOW 상태로 유지. 버튼을 눌렀을 때 핀의 상태가 HIGH로 변함.
   * 풀업/풀다운 저항은 불안정한 상태(즉, 플로팅)를 방지하고 안정적인 입력을 제공.
> 플로팅(Floating)이란?   
> 특정 노드가 어떠한 전압(0V 또는 VCC)에도 명확히 연결되지 않은 상태.   
> 전압이 불안정하여 0V, 5V 또는 그 중간값이 될 수 있어 예측 불가능한 상태.   
> 플로팅 상태에서는 노이즈에 취약하며, 회로의 동작이 불안정해질 가능성이 높음.   

> 플로팅 현상을 해결하는 방법   
> 풀업 저항과 풀다운 저항을 사용하여 입력 신호를 항상 High(1) 또는 Low(0) 상태로 유지함으로써 안정적인 회로 동작을 보장.   

#### 6) PWM (Pulse Width Modulation)   
PWM을 통해 GPIO 핀은 아날로그 신호처럼 동작할 수 있다. PWM은 디지털 신호를 사용하여 아날로그와 유사한 동작을 구현할 수 있게 한다.  
- 예시) 
   * LED 밝기 조절 - LED의 밝기를 부드럽게 변경.
   * 모터 속도 제어 - 듀티 사이클을 조절하여 DC 모터의 속도를 제어.
   * 부저 사운드 생성 - 주파수를 변경하여 다양한 음을 생성.
   * 서보 모터 제어 - PWM을 사용하여 각도를 조절.

#### 7) 인터럽트 기능   
GPIO 핀은 외부 신호에 반응하여 인터럽트를 발생시킬 수 있음. 인터럽트는 특정 핀에서 상태 변화가 감지되었을 때, 코드 실행을 잠시 멈추고 인터럽트 서비스 루틴(ISR)을 실행하는 기능이다. 이는 외부 이벤트에 즉각 반응할 수 있게 함.

#### 8) 전압 수준   
GPIO 핀의 전압 수준은 마이크로컨트롤러의 운영 전압에 따라 달라짐. 예를 들어, ESP32는 보통 3.3V를 사용하고, Arduino의 일부 보드는 5V를 사용할 수 있음. 이 점은 다른 장치와 연결 시 주의해야 할 부분이다.

## 3. ESP32 GPIO 핀 특성
ESP32는 34개의 GPIO 핀을 제공하며, 각 핀은 다음과 같은 특징을 가진다.  

* 입력 및 출력 모드 지원: 대부분의 핀은 입력 및 출력으로 설정할 수 있음.
* 아날로그 입력/출력 지원: 일부 핀은 아날로그 입력(ADC) 또는 아날로그 출력(DAC)을 지원.
* PWM 출력: PWM 기능을 지원하는 핀이 있고, 이를 통해 아날로그 신호를 모방할 수 있음.
* 인터럽트 기능: 핀에 변화를 감지하고 인터럽트를 발생 시킬 수 있는 기능이 있음.

## 4. GPIO의 실제 사용 예
* 입력 예: 버튼을 눌렀을 때, GPIO 핀에 연결된 버튼이 LOW 또는 HIGH 신호를 보내고, 이를 기반으로 프로그램을 제어.
* 출력 예: LED를 GPIO 핀에 연결하여, 핀을 HIGH로 설정하면 LED가 켜지고, LOW로 설정하면 LED가 꺼짐.

## 5. GPIO 제어 함수 (Arduino 예시)
`pinMode(pin, mode);` – 핀의 모드 설정. mode는 INPUT, OUTPUT, INPUT_PULLUP 등이 됨.   
`digitalRead(pin);` – 핀의 디지털 값 읽기.  
`digitalWrite(pin, value);` – 핀에 디지털 값 출력.  
`analogRead(pin);` – 아날로그 값 읽기. (아날로그 핀에서).     
`nalogWrite(pin, value);` – PWM 신호 출력.     

### ✅결론
> GPIO는 매우 중요한 마이크로컨트롤러의 입출력 장치이다. 이를 통해 다양한 센서, 액추에이터를 제어하고, 마이크로컨트롤러와 외부 장치 간의 신호를 주고받을 수 있다. GPIO 핀의 특성 및 기능을 잘 이해하고 활용하면 더 많은 프로젝트를 효율적으로 구현할 수 있다.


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
결과   

https://github.com/user-attachments/assets/d1921e46-1ba8-4ba4-a541-b1814d2926f7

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
결과   

https://github.com/user-attachments/assets/a864e4e3-7ddc-48d7-8b21-9fd751dca4bc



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
int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin);
  digitalWrite(ledPin, !buttonState); // 버튼 상태 반전하여 LED ON/OFF
}
```   
결과   

https://github.com/user-attachments/assets/98ae1264-8b43-49a1-8558-d9711ecf90cf

# 실습 이후
* ESP32 보드와 PC간 케이블 연결 재차 확인.  
→ 지난 주차 개발환경 설치 당시 겪었던 오류를 다시 한 번 겪게 됨. 코드에 문제가 없지만, 업로드가 되지 않는 현상 발생.   
→ 이미 한 번 겪었던 실수 였기에 경험을 바탕으로 빠르게 문제를 해결할 수 있었음.
* 버튼 상태를 반전하기 위한 코드가 `!buttonState`라는 것을 알게 됨.