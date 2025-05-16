# 강의 내용
## Firebase
### 1. Firebase란?
>Firebase는 Google이 제공하는 모바일 및 웹 애플리케이션 개발 플랫폼이며, 서버 없이 빠르게 앱을 개발하고, 사용자 데이터를 저장·분석하며, 실시간으로 기능을 확장할 수 있다.

### 2. Firebase 특징
- **BaaS (Backend-as-a-Service):** 서버 구축 없이 데이터 저장, 인증, 호스팅 등 백엔드 기능 제공
- **실시간 데이터 처리:** 데이터 변경을 클라이언트에 실시간으로 반영
- **크로스 플랫폼 지원:** Android, iOS, 웹 등 다양한 플랫폼 지원
- **구글 생태계와의 통합:** Google Cloud, Analytics, AdMob 등과 손쉽게 연동

### 3. Firebase 주요 서비스
서비스명 | 기능
-- | --
**Realtime Database** | JSON 기반 NoSQL 실시간 데이터베이스
**Firestore** | 확장성과 쿼리 기능이 강화된 클라우드 NoSQL DB
**Authentication** | 사용자 인증 (이메일, 구글, 페이스북, 익명 등)
**Hosting** | 정적 웹 사이트 배포
**Cloud Functions** | 서버리스 함수 실행
**Cloud Storage** | 이미지, 동영상 등 대용량 파일 저장
**Analytics** | 사용자 행동 분석 및 보고서 제공

### 4. Firebase 장점
- 서버 개발 없이 빠른 MVP 제작 가능
- 실시간 데이터 처리에 최적화
- 보안 규칙 설정이 유연함
- 다양한 라이브러리 및 SDK 제공
- IoT, 모바일, 웹 프로젝트에 모두 적합

>Firebase와 IoT
>>Firebase는 IoT 데이터 수집 및 시각화에 매우 적합   
복잡한 서버 인프라 없이도 실시간 모니터링 앱 구축 가능   

---

## NTP
### 1. NTP란?
>**NTP(Network Time Protocol)**는 컴퓨터 시스템이 인터넷을 통해 정확한 시간을 동기화할 수 있도록 도와주는 통신 프로토콜, 국제 표준 시간(UTC)을 기준으로 여러 장치들이 동일한 시각을 유지하게 한다.

### 2. NTP 필요 이유
- **시간 동기화** | 여러 장치 간에 동일한 기준 시각 유지 필요
- **타임스탬프 기록** | 센서값을 시간 순으로 기록하거나 분석하려면 정확한 시간 정보 필요
- **로그 정렬 및 추적** | Firebase나 클라우드 DB에 저장된 데이터를 시간 순서로 정렬
- **보안 프로토콜** | 인증서 만료 시간 등 시간 기준의 보안 기술 구현에 필수

### 3. NTP 원리
- ESP32와 같은 디바이스가 인터넷상의 **NTP 서버**에 현재 시간을 요청
- 서버는 응답으로 정확한 UTC **시간**을 전송
- ESP32는 이를 수신하여 내부 시간을 보정

### 4. 대표 NTP Server
주소 | 설명
-- | --
**pool.ntp.org** | 전 세계적으로 가장 널리 사용되는 NTP 서버
**time.google.com** | 구글이 제공하는 안정적인 NTP 서버
**ntp.korea.kr** | 한국인터넷진흥원(KISA)에서 제공하는 한국 공식 시간 서버
**asia.pool.ntp.org** | 아시아 지역 최적화 서버 그룹

### 5. 주의사항
- **인터넷 연결**이 반드시 필요
- 처음 부팅 후 **NTP 응답 대기 시간**이 수초 걸릴 수 있음
- 타임존 처리는 코드 상에서 별도 **로직** 필요 (한국 시간은 UTC+9)

---
### Firebase Hosting
>Firebase Hosting은 "웹사이트 배포 공간(CDN + HTTPS)"을 제공할 뿐, 직접 웹페이지를 만들어주는 도구는 아님

#### 전체 흐름
**1단계: 웹사이트 파일 직접 제작**
- PC에서 HTML, CSS, JavaScript로 웹사이트 개발

**2단계: Firebase CLI로 초기화**
```
firebase init
```
- `public` 폴더 설정 -> 여기에 웹사이트 파일 넣음
- 기존 Firebase 프로젝트와 연동

**3단계: 배포**
```
firebase deploy
```
- `public/index.html` 기준으로 전체 사이트가 Firebase Hosting으로 배포
- **결과:** `http://your-project-id.web.app` 주소에서 접속 가능

> 'Firebase Hosting'은 **배포**하는 플랫폼이다.

---
## 조도 센서
### 조도 센서란?
> 조도 센서는 빛의 밝기를 측정하는 센서. 아날로그 or 디지털 값으로 광량을 감지해 기기에 전달   
사람이 느끼는 밝기와 유사하게 반응하며, IoT 환경 등에 사용됨

### 조도 센서 종류
종류 | 특징 | 인터페이스
-- | -- | --
**CDS 셀 (광저항)** | 저렴하고 단순, 정확도 낮음 | 아날로그
**Photodiode** | 응답속도 빠름, 정밀한 측정 | 아날로그
**TSL2561 / BH1750** | 디지털 출력, 고정밀 | I2C
**APDS-9960** | 조도 외 제스처 인식 지원 | I2C

### 조도 센서 원리
- 빛이 강할수록 센서 내부의 **저항값이 감소**한다 (CDS 기준)
- 마이크로컨트롤러(예: ESP32, 아두이노)는 **아날로그** 핀을 통해 입력값을 읽는다.
- 예) 0 (어두움) ~ 4095 (밝음) 범위의 값이 출력됨

### 주의사항 및 팁
- 실내 형광등/태양광/LED 등 다양한 조명에서 값이 다르게 나올 수 있음
- 센서 위치를 고려해 설치하라 (직사광선 피하기)
- 아날로그 노이즈 방지를 위해 평균값 필터링 기법 적용이 효과적

>**조도 센서**는 단순하지만 다양한 환경에서 활용 가능한 센서로, 센서 값을 단순히 측정하는 것을 넘어서, 자동화 제어 및 클라우드 기반 서비스와 연동하면 실생활에서 매우 유용한 스마트 시스템으로 발전시킬 수 있음

---
# 실습 내용
### 학습 목표 및 개요
- 학습목표: ESP32에서 수집한 센서 데이터를 Firebase Realtime Database에 저장하고 이를 활용해 데이터를 시각화 및 제어하는 방법을 익힌다.
- 핵심 키워드: ESP32, IoT, Firebase, 실시간 데이터베이스, 빛 센서, 웹앱 호스팅

### 준비물
- ESP32 보드
- ESP32 확장 쉴드
- 빛 감지 센서
- Firebase 계정 (구글 아이디 사용)

### 회로 연결
![image](https://github.com/user-attachments/assets/312fcccc-160a-4696-b10f-6d0fcdc7b942)


### Firebase 프로젝트 설정
**(1) 프로젝트 생성**
- https://console.firebase.google.com/ 접속
- ‘프로젝트 만들기’ 클릭 → 프로젝트 이름 설정 → 기본 설정 완료

**(2) Realtime Database 생성**
- 메뉴에서 ‘Build > Realtime Database’ 선택
- 테스트 모드로 설정
- 데이터베이스 URL 복사

**(3) 인증(Authentication)**
- 익명(Anonymous) 로그인 설정을 활성화

**(4) 웹 API 키 확인**
- 프로젝트 설정 > 일반 탭 > 웹 API 키 복사

## 실습 1


**실습 코드**
```
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.setInt(firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.getInt(firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```



**실습 결과**
https://github.com/user-attachments/assets/b820e4e3-8090-42d9-bccc-d5876f8f79b2




## 실습 2


**실습 코드**
```
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```


**실습 결과**
https://github.com/user-attachments/assets/b5fb9c2e-eeb3-419b-9245-297e61fcd432




## 실습 3


**실습 코드**
```
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-light-sensor-f53ef-default-rtdb.firebaseio.com/"  //"https://esp32-light-sensor-49d0d-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "AIzaSyDrJa0Qa7hLSShla3b2ExdgkTgaJ26prOw"  //"AIzaSyDpwhvYS26vq2UowbTusA502vJucotAPMI"
#define WIFI_SSID "MH_iPhone"
#define WIFI_PASSWORD "alsgur12!"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```


**실습 결과**
![image](https://github.com/user-attachments/assets/8bc4c04b-cd15-41f6-a3f2-c3153fd4028f)



## 실습 4


**실습 결과**
![image](https://github.com/user-attachments/assets/88151e16-b0a0-4d29-be79-34dcbec7f35f)


## 실습 5


**실습 결과**
![image](https://github.com/user-attachments/assets/99d122da-bdae-410c-a970-f21fe8bff9ce)

Hosting URL: https://esp32-light-sensor-f53ef.web.app

---

## 실습 이후
CLI 실습 중 GitHub의 repository와 연결하여 할 수 있지만 반복된 실패로 GitHub와 연결을 하지 않는 호스팅 설정 이후 URL을 받아 실습 진행


첫 번째 실습 과정 중에서 `if (Firebase.RTDB.getInt(&firebaseData, "/ledState"))` 이와 같은 부분과 set 부분을 `if (Firebase.setInt(firebaseData, "/ledState", 0))` 이와 같이 `RTDB`와 참조(&)를 제거하고 실행하니 정상적으로 코드가 작동하는 것을 확인


