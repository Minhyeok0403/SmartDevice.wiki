# 강의 내용
## 1. IP 주소란?
>IP 주소는 인터넷에 연결된 기기를 식별하기 위한 고유한 주소로, 두 가지 주요 형식이 존재

- IPv4: 예를 들어 `192.168.0.1`과 같은 4개의 숫자 그룹으로 구성

- IPv6: 예를 들어 `2001:0db8:85a3:0000:0000:8a2e:0370:7334`와 같은 16진수로 된 8개의 그룹으로 구성​

### IP 주소의 종류

1. 공인 IP 주소 (Public IP Address)

    * 인터넷 서비스 제공업체(ISP)가 부여하며, 전 세계에서 고유하고, 인터넷 상에서 데이터를 주고받을 때 사용

2. 사설 IP 주소 (Private IP Address)

    * 가정이나 회사 등의 내부 네트워크에서 사용되며, 외부에서는 접근할 수 없음(예시: `192.168.x.x`, `10.x.x.x`)

### IP 주소 확인 방법

- Windows: 명령 프롬프트에서 `ipconfig` 명령어 입력

- macOS/Linux: 터미널에서 `ifconfig` 또는 `ip a` 명령어 입력

- 웹사이트: `whatismyip.com`과 같은 사이트를 통해 공인 IP 확인​

## 2. 서버 운영과 IP 주소
- **고정 IP**

    - 서버 운영 시 항상 동일한 IP 주소를 사용하여 외부에서의 접근이 용이

    - 웹 서버나 원격 관리가 필요한 서버에 적합

- **유동 IP**

    - 인터넷 서비스 제공업체(ISP)가 주기적으로 변경하는 IP 주소

    - 변경 시 외부에서의 접근이 어려움​

### 유동 IP로 서버 운영

- DDNS (Dynamic DNS): 유동 IP 주소가 변경될 때마다 자동으로 새로운 IP 주소를 도메인 이름에 연결해주는 서비스
    - 예: `myhome.ddns.net`과 같은 도메인을 통해 언제든지 서버에 접속 가능

### 사설 IP로 서버 운영
- 내부 네트워크에서만 사용: 사설 IP를 사용하여 가정이나 회사 내부에서만 서버를 운영 가능
    - 예: 내부 네트워크에서 `192.168.1.10`과 같은 사설 IP 주소로 서버에 접근​

- 외부에서 사설 IP 서버에 접근하기
   - 포트 포워딩 (Port Forwarding): 라우터에서 특정 포트를 외부에서 내부 네트워크의 특정 장치로 전달하도록 설정하는 방법
        - 예: 외부에서 `myhome.ddns.net:8080`으로 접속하면 내부 네트워크의 `192.168.1.10:8080`으로 연결

### 요약
- IP 주소는 인터넷에 연결된 기기를 식별하는 고유한 주소로, 공인 IP와 사설 IP로 구분됨

- 서버 운영 시 고정 IP는 외부에서의 접근이 용이하지만, 유동 IP를 사용할 경우 DDNS 서비스를 통해 해결 가능

- 사설 IP를 사용하여 내부 네트워크에서만 서버를 운영하거나, 포트 포워딩을 통해 외부에서의 접근을 설정 가능

# 실습 과정
> DHT11 온습도 센서

### 🔹준비물
* ESP32
* ESP32 확장 쉴드
* DH11 센서 모듈

### 🔹회로 연결
* DH11 센서 모듈
    * S(신호): D18
    * VCC(전원): 3.3V
    * GND(접지): GND
<img src = "https://github.com/user-attachments/assets/4addc236-5bac-42b6-bff1-d1c9fd5f84f9" width="800">

### 🔹라이브러리 설치
* `DHT sensor library by Adafruit`
* `Adafruit Unified Sensor`
---
## 1. Serial Monitor로 온습도 변화 확인 / Web Server에서 TEXT 기반 실습

### 🔹**예제 코드**
```
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// Wi-Fi 정보 입력
const char* ssid = "MH_iPhone";
const char* password = "1234";

// DHT 센서 설정
#define DHTPIN 18
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

// 웹서버 객체 생성
AsyncWebServer server(80);

// 온도 읽기 함수
String readDHTTemperature() {
  float t = dht.readTemperature();
  if (isnan(t)) {
    Serial.println("온도 읽기 실패");
    return "--";
  } else {
    Serial.print("온도: ");
    Serial.println(t);
    return String(t);
  }
}

// 습도 읽기 함수
String readDHTHumidity() {
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("습도 읽기 실패");
    return "--";
  } else {
    Serial.print("습도: ");
    Serial.println(h);
    return String(h);
  }
}

void setup() {
  Serial.begin(115200);
  dht.begin();

  // Wi-Fi 연결
  Serial.print("Wi-Fi 연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("\nWi-Fi 연결됨. IP 주소:");
  Serial.println(WiFi.localIP());

  // 루트 페이지: 텍스트로 온습도 정보 출력
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    String msg = "=== ESP32 온습도 정보 ===\n";
    msg += "온도: " + readDHTTemperature() + " °C\n";
    msg += "습도: " + readDHTHumidity() + " %\n";
    msg += "\n개별 확인: /temperature 또는 /humidity";
    request->send(200, "text/plain; charset=utf-8", msg);
  });

  // 온도 전용 요청 처리
  server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain; charset=utf-8", readDHTTemperature());
  });

  // 습도 전용 요청 처리
  server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain; charset=utf-8", readDHTHumidity());
  });

  server.begin();
}

void loop() {
  // 비동기 웹서버: loop 비워둠
}
```

### 🔹실습 과정
1. ESP32와 웹 서버 확인할 브라우저를 네트워크(Hot Spot)에 연결

2. 위 예제 코드를 업로드하여 실행

3. Arduino IDE의 시리얼 모니터와 주어진 웹 IP주소로 텍스트로 표현된 온습도 변화 확인

![image](https://github.com/user-attachments/assets/294b68f0-3bc5-4252-94e7-5f9e9808408c)



---
## 2. Web Server에서 HTML/CSS 적용 실습

🔹 **예제 코드**
```
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// 실습 환경의 WIFI아이디와 비밀번호로 수정하세요.
const char* ssid = "MH_iPhone";
const char* password = "1234";

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE    DHT11     // 
// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

// 인덱스 HTML 페이지
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" 
    href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" 
    integrity=
    "sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" 
    crossorigin="anonymous">
  <style>
    html {
      font-family: Arial;
      display: inline-block;
      margin: 0px auto;
      text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
    <span class="dht-labels">온도</span>
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i>
    <span class="dht-labels">습도</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/temperature" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 온도 값을 업데이트합니다.
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 2000); // 2초 간격으로 업데이트합니다.

setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/humidity" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 습도 값을 업데이트합니다.
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 2000); //2초 간격으로 업데이트합니다.
</script>
</html>
)rawliteral";

// 플레이스홀더를 DHT 값으로 대체하는 함수
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
    return String();
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
}

// ESP32 로컬 IP 주소 출력
Serial.println(WiFi.localIP());

// 루트(/) 웹 페이지 라우팅
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/html", index_html, processor);
});

// "/temperature" 엔드포인트에 대한 GET 요청 처리
server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTTemperature().c_str());
});

// "/humidity" 엔드포인트에 대한 GET 요청 처리
server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTHumidity().c_str());
});

// 서버 시작
server.begin();
}

void loop(){

}
```

### 🔹실습 과정
1. ESP32와 웹 서버 확인할 브라우저를 네트워크(Hot Spot)에 연결

2. 위 예제 코드를 업로드하여 실행

3. 주어진 웹 IP주소로 HTML/CSS로 꾸며진 온습도 변화 확인

![image](https://github.com/user-attachments/assets/47617d81-4b34-4cff-89b4-045bf7144493)


---
## 3. 로컬 서버를 외부 인터넷에 노출시켜 접속하는 실습(Ngrok)

### 🔹실습 과정
1. ESP32와 웹 서버 확인할 브라우저를 네트워크(Hot Spot)에 연결한 뒤 웹 서버에 비추고 싶은 예제 코드 업로드

2. [Ngrok](https://ngrok.com/)사이트 접속 후 가입 후 [Download](https://ngrok.com/downloads/windows?tab=download)페이지에서 본인OS확인 후 다운로드, 압축

3. 로그인 후 왼쪽 **Your Authtoken**에서 본인 인증키 받아 복사하기

4. 방금 다운로드 받은 Ngrok.exe 실행파일을 실행하여 ngrok config add-authtoken <본인 인증키>명령을 통해 저장시킴

5. 이후 ngrok http 웹IP 주소:서버 포트(ex : 172.20.10.3:80) 입력

<img src = "https://github.com/user-attachments/assets/5a50b506-8e94-41cf-9f30-408b1ad4ed5d" width = "800">

6. 받은 URL 주소를 타고 들어가게 되면 외부에서도 IP에 접근할 수 있게 됨

<img src = "https://github.com/user-attachments/assets/5de25b61-027b-4dc9-8d19-92c3b1cc5408" width = "70%">
<img src = "https://github.com/user-attachments/assets/d2647af0-dd04-4b9a-9a68-81ec7a80c0a4" height = "600">

>두 IP가 다른 이유는 같은 날 캡처하지 못해서 그렇습니다.



---
## 실습 이후
- 웹 서버에서 글자 깨짐 현상이 발생했다면 `request->send(200, "text/plain;", msg);`에서 `charset=utf-8`을 추가하여 `request->send(200, "text/plain; charset=utf-8", msg);`변경하여 글자 깨짐 현상 극복
- ngrok.exe 실행한 후 인증키 저장을 하는 과정 중 오류가 뜬다면, 파일 다운로드 후 압축했는지 확인하고, 재부팅 하다보면 저장됨
- 인증키 저장한 뒤 `ngrok tcp 172.20.10.3:80`를 입력했는데 오류가 발생, ngrok 사이트 해외 결제 가능 카드 등록하여 이용하라고 하는데, 본인 해외 결제 카드가 없다면 `ngrok http 172.20.10.3:80`를 입력하여 카드 등록없이 ngrok을 통해 IP주소를 받을 수 있음

