# 강의 내용
## **ESP32 Wi-Fi 모드**
>ESP32는 강력한 Wi-Fi 기능을 내장하고 있어서, 무선 네트워크에 연결하거나 자체적으로 Wi-Fi 네트워크를 생성함, 이 기능을 통해 다양한 IoT 응용이 가능해지는데요, 크게 **STA 모드**(Station 모드)와 **AP 모드**(Access Point 모드)로 구분됨

##  **1. STA 모드 (Station Mode)**
- **개념**:
    - ESP32가 Wi-Fi 클라이언트(사용자 기기)로 동작하여 기존 Wi-Fi 공유기에 연결됨
- **특징**:
    - 기존 Wi-Fi 네트워크에 접속 가능
    - 공유기로부터 로컬 IP 주소를 할당
    - 인터넷 사용이 가능하며, 네트워크 내 다른 장치들과 통신 가능
- **예시 코드**:
```
WiFi.begin("MyWiFi", "MyPassword");

while (WiFi.status() != WL_CONNECTED) {
  delay(1000);
  Serial.println("Connecting...");
}

Serial.println("Connected with IP:");
Serial.println(WiFi.localIP());
```

- **활용 예시**:
    - 웹 브라우저로 ESP32 IP 접속
    - 센서 데이터를 웹 서버를 통해 확인
    - LED 등의 장치를 원격 제어


## 2. AP 모드 (Access Point Mode) 

- **개념**:
    - ESP32가 Wi-Fi 공유기 역할을 하여 다른 기기들이 직접 연결함
- **특징**:
    - 인터넷 없이도 로컬 통신이 가능
    - SSID 및 비밀번호를 직접 설정 가능
    - 연결된 장치는 ESP32에서 제공하는 페이지/서비스에 접근 가능
- **예시 코드**:
```
WiFi.softAP("ESP32-AccessPoint", "12345678");

IPAddress IP = WiFi.softAPIP();
Serial.println("AP IP address: ");
Serial.println(IP);
```

- **활용 예시**:
    - Wi-Fi가 없는 환경(캠핑장, 농장 등)에서 ESP32에 직접 접속하여 제어
    - 앱이나 브라우저를 통해 ESP32의 서비스에 접근

## 3. 혼합 모드 (STA + AP Mode)

- **개념**:
    - ESP32가 STA 모드와 AP 모드를 동시에 운영하여, 다른 Wi-Fi 네트워크에 연결되면서 자체 네트워크도 제공
- **특징**:
    - 인터넷에 연결된 상태에서 다른 기기들이 ESP32에 직접 접속
- **예시 코드**:
```
  WiFi.mode(WIFI_AP_STA);
  WiFi.begin("MyWiFi", "MyPassword");
  WiFi.softAP("ESP32-AccessPoint", "12345678");
```
>이 모드는 ESP32를 중간 다리 역할로 활용할 때 유용

### STA 모드 vs AP 모드 비교

항목 | STA 모드 | AP 모드
-- | -- | --
역할 | Wi-Fi 클라이언트 | Wi-Fi 공유기
인터넷 접속 | 가능 | 불가능(기본)
사용 환경 | 기존 네트워크 환경 | 독립적인 환경 (외부, 현장 등)
연결 장치 | ESP32 → 공유기 | 스마트폰/PC → ESP32
활용 예 | 웹 서버, 클라우드 연결 | 로컬 제어, 오프라인 제어

## **Web Server**

- **Web이란**
>여러 정보들을 링크를 통해 효율적으로 접근할 수 있는 인터넷 상에서 동작하는 전 지구적인 정보 시스템
- **Web Server란**
>웹 서버(Web Server)는 웹 브라우저로부터 요청을 받아 웹 페이지(HTML), 이미지, 동영상 같은 웹 콘텐츠를 전달해주는 소프트웨어 프로그램

- **Web Server 작동 방식**

웹 서버는 기본적으로 **요청(Request) → 응답(Response)** 구조로 동작

- **예시 상황**: 브라우저에 `http://www.naver.com`을 입력 가정

1. **요청(Request)**: 당신의 브라우저(클라이언트)는 `www.naver.com` 주소를 가진 웹 서버에게 “홈페이지 보여줘” 요청 (HTTP 요청)
2. **처리(웹 서버)**: 네이버 웹 서버는 그 요청을 받고, 해당하는 HTML 파일이나 동적 웹 페이지를 처리
3. **응답(Response)**: 처리한 결과물(HTML, 이미지, 동영상 등)을 다시 브라우저에게 전달
4. **표시(브라우저)**: 브라우저는 전달 받은 HTML을 분석하고 예쁘게 그려서(렌더링) 사용자에게 보여줌

- **웹 서버가 전달하는 것**:
    - **HTML 문서**
    - **이미지 파일**
    - **스타일 시트**
    - **자바스크립트**
    - **동영상**
- **대표적인 웹 서버 소프트웨어**

이름 | 특징
-- | --
Apache HTTP Server | 가장 오래되고 널리 쓰임, 다양한 기능
Nginx | 가볍고 빠름, 정적 파일 처리에 강점
Microsoft IIS | 윈도우 서버에서 주로 사용
LiteSpeed | 고성능, 유료와 무료 버전 있음

---
# 실습

## 간단한 웹 서버 구축
- **실습 목표**: ESP32를 이용해 Wi-Fi에 연결해, 간단한 웹 서버를 만들어 클라이언트가 브라우저로 접속했을 때 `"Hello from ESP32!"`라는 메세지를 보내기

- **실습 과정**
1. AP로 활용할ESP32와 PC연결 

2. 아래 코드에서 Wi-Fi 설정
```
const char* ssid = "MH_iPhone";
const char* password = "1234";
```
3. 코드 업로드 후 시리얼 모니터에 보이는 IP주소로 브라우저 접속해 메세지 확인

- **예제 코드**
```
#include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
#include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

const char* ssid = "MH_iPhone";             // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "1234";     // Wi-Fi의 비밀번호를 입력합니다.

WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}

void setup() {
  Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
  Serial.println("Connected to WiFi");           
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.

  while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
      delay(500);
      Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

  server.begin();                                // 서버를 시작합니다.
}

void loop() {
  server.handleClient();                         // 클라이언트의 요청을 처리합니다.
}
```
> 자세한 [코드 설명](https://github.com/dhryu60/SmartDevice_2025-1/wiki/6%EC%A3%BC%EC%B0%A8_%EC%B0%B8%EA%B3%A0-:--%EA%B0%84%EB%8B%A8%ED%95%9C-%EC%9B%B9%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%B6%95-%EC%BD%94%EB%93%9C-%EC%84%A4%EB%AA%85)
- **실습 결과**
<img src="https://github.com/user-attachments/assets/7466fa8b-e8c8-43c8-a12f-839c5bde008f" width="1000">


## 내장 LED 제어하는 웹 서버
- **실습 목표**: 구축한 웹 서버를 활용해 GPIO 2번 핀을 ON/OFF 제어하는 웹 페이지 만들기

- **실습 과정**

<img src="https://github.com/user-attachments/assets/4e6af917-2d59-4f6e-894d-82065ef9d8a8" height="300"><br>
1. 위와 같은 라이브러리 설치

2. 아래 코드에서 Wi-Fi 설정
```
const char* ssid = "MH_iPhone";
const char* password = "1234";
```
3. 코드 업로드 후 시리얼 모니터에 보이는 IP주소로 브라우저 접속해 ESP32의 LED 제어

- **예제 코드**
```
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>

// Replace with your network credentials
const char* ssid = "MH_iPhone";
const char* password = "1234";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}
```
> 자세한 [코드 설명](https://github.com/dhryu60/SmartDevice_2025-1/wiki/6%EC%A3%BC%EC%B0%A8_%EC%B0%B8%EA%B3%A0-:--%EB%82%B4%EC%9E%A5-LED%EB%A5%BC-%EC%A0%9C%EC%96%B4%ED%95%98%EB%8A%94-%EC%9B%B9%EC%84%9C%EB%B2%84)
- **실습 결과**

https://github.com/user-attachments/assets/06808512-9734-4786-8e19-439c56e7a2a1



### 실습 이후
- ESP32에 Wi-Fi를 연결하는 것은 물론 browser를 확인할 pc나 스마트폰 또한 같은 Wi-Fi(HOT SPOT)를 연결해야 함<br>
→ 브라우저에 접속할 PC/스마트폰이 ESP32에 활성화 시킨 Wi-Fi와 다르면 IP주소에 접근할 수 없음
- iPhone 개인용 핫스팟 사용 시, "호환성 최대화" 활성화 해줘야 연결되는 것을 확인할 수 있음
- 두 번째 실습 과정 중

<img src="https://github.com/user-attachments/assets/3de00b50-32fa-4723-bef3-d076893901bc" height="200">

위 기존 예제 속 라이브러리 원활히 작동되지 않아 `#include <ESPAsyncWebSrv.h>` 대신 `#include <ESPAsyncWebServer.h>`의 라이브러리를 설치하여 실행하였더니 원활히 코드가 실행되었음.
