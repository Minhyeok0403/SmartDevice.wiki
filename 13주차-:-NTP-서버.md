# 강의 내용
### 1. OLED 디스플레이란?
**OLED**(**Organic Light Emitting Diode**)는 자체 발광형 디스플레이로, 백라이트 없이도 선명한 화질과 얇은 두께, 낮은 전력 소모 제공

* 일반적으로 사용되는 크기와 해상도
    * 크기: 0.96인치, 1.3인치, 1.5인치
    * 해상도: 128x64, 128x32

* **색상**은 단색(흰색, 파랑 등) 또는 컬러 OLED가 있고, 본 강의에서는 단색 OLED를 사용

### 2. I2C 인터페이스란?
**I2C**(**Inter-Integrated Circuit**)는 마이크로컨트롤러와 주변 장치를 연결하는 직렬 통신 프로토콜

* 두 개의 라인(SDA: 데이터, SCL: 클럭)으로 여러 슬레이브 장치를 제어할 수 있다

* 통신 속도는 표준 모드(100kHz)와 패스트 모드(400kHz) 등이 있다

### 3. ESP32와 OLED I2C 연결 핀 예시
ESP32는 기본적으로 I2C를 지원
* 일반적인 핀 연결: 
    * SDA: GPIO 21
    * SCL: GPIO 22
    * VCC: 3.3V 또는 5V (모듈에 따라 다름)
    * GND: GND

>보드에 따라 핀 번호가 다를 수 있으므로, 사용 중인 보드의 데이터시트 참고

### 4. OLED 제어를 위한 라이브러리
* ESP32에서 OLED를 제어하려면 다음 라이브러리 설치
>* Adafruit_SSD1306: OLED 드라이버 라이브러리
>* Adafruit_GFX: 기본 그래픽 처리 라이브러리

Arduino IDE의 [**라이브러리 관리자**]를 열고, 위 두 가지를 검색하여 설치할 수 있다

### 5. 통신 원리 요약
1. ESP32는 SDA/SCL 라인을 통해 OLED에 명령과 데이터 전송

2. OLED는 받은 데이터를 디스플레이에 출력

3. I2C 주소(기본값 0x3C)를 통해 슬레이브 장치 식별

---

# 실습 내용
### 학습 목표
ESP32를 이용하여 NTP 서버로부터 시간 정보를 가져와 OLED 디스플레이에 표시하는 방법 학습

### 준비물
- ESP32
- ESP32 확장 실드
- OLED 디스플레이

### 회로 연결
![image](https://github.com/user-attachments/assets/d95bc11f-eb80-41b3-8a49-aa8c1d7272e1)

**라이브러리**<BR>
`Adafruit_SSD1306` 라이브러리와 `Adafruit_GFX` 라이브러리 두 가지 라이브러리를 설치

![image](https://github.com/user-attachments/assets/23a447ba-3d11-46a6-8aae-f9942c39b429)
![image](https://github.com/user-attachments/assets/5c1ea07f-e6b8-4755-8ef7-df89133dfb40)

## 실습 1
> ESP32에서 OLED 활용하기
### 실습 코드
```
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}
```

### 실습 결과
<img src = "https://github.com/user-attachments/assets/6a8c1d78-ba9e-457c-b860-4e766a3e589a" height = 500>

* 폰트 크기 다르게 하기
<img src = "https://github.com/user-attachments/assets/53142dce-cf2e-4308-aed8-046fdd6228b1" height = 500>

* 다른 메세지 출력
<img src = "https://github.com/user-attachments/assets/ef014c0f-21e3-4aa7-940c-9126c1987434" height = 500>


## 실습 2
> NTP 서버 활용하여 OLED에 현재시간 Display 하기

### 실습 코드
```
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
```

### 실습 결과
<img src = "https://github.com/user-attachments/assets/bd055ad9-ed4b-4853-ae52-c09a7fac7d27" height = 600>


---
## 실습 이후
* OLED 실습을 통해 디스플레이를 통해 내가 원하는 텍스트를 여러가지 폰트로 확인할 수 있다는 것에 흥미를 느끼게 되었다.
* NTP서버를 활용한 실습을 통해 더 자세하기 알아보게 되었다.
* **NTP(Network Time Protocol)** 시스템 간 시간을 정확히 동기화 하기 위한 프로토콜이며 신뢰성을 확보하기 위해 **계층적** 구조 (Stratum 0 ~ 15)로 설계되어 있다.
* NTP는 4가지 타임스탬프를 사용하여 네트워크 지연 및 편향을 보정
>* T1: 클라이언트가 요청 전송 시각
>* T2: 서버가 요청 수신 시각
>* T3: 서버가 응답 전송 시각
>* T4: 클라이언트가 응답 수신 시

>왕복 지연 시간과 오차를 계산해 클라이언트의 시계를 조정

* NTP 응용 분야
>* 서버 간 로그 동기화
>* 금융 거래 시간 정확도 보장
>* IoT 기기 시간 기준 제공
>* 실시간 데이터 처리 시스템
>* 보안 (인증서 유효 시간, Kerberos 등)
