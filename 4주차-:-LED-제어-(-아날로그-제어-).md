PWM 실습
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
가변저항 실습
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