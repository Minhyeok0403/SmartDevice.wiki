# 강의 내용 정리
## MQTT란?
>MQTT (Message Queuing Telemetry Transport) 는 사물인터넷(IoT)과 머신투머신(M2M) 통신을 위해 고안된 초경량 메시지 통신 프로토콜이다. 1999년 IBM에서 처음 개발되었으며, 낮은 대역폭, 높은 신뢰성, 적은 전력 소비가 필요한 환경에 최적화되어 있다.

<br>

## MQTT의 기본 개념
* 발행(Publish) 와 구독(Subscribe) 기반으로 동작
* 장치(클라이언트)는 메시지를 토픽(Topic) 에 발행하고, 다른 장치들은 해당 토픽을 구독하여 메시지를 수신
* 통신은 브로커(Broker) 라는 중개 서버를 통해 이뤄짐

<br>

## MQTT 통신 구조
```
[Publisher] → [Broker] → [Subscriber]
```
* Publisher: 특정 토픽에 메시지를 발행
* Broker: 메시지를 수신하고, 구독자에게 전달
* Subscriber: 관심 있는 토픽을 구독하고 메시지를 받음
![image](https://github.com/user-attachments/assets/5927592f-0143-4dc8-bf87-2cdbf23b16f5)

<br>

## MQTT 주요 용어

용어 | 설명
-- | --
**Client** | MQTT 통신에 참여하는 장치 또는 프로그램
**Broker** | 클라이언트 간 메시지 중계 서버
**Publish** | 토픽에 메시지를 보내는 행위
**Subscribe** | 특정 토픽에 대해 메시지를 받겠다고 등록하는 행위
**Topic** | 메시지를 주고받는 가상의 채널 경로
**Payload* | 실제로 전송되는 데이터 내용
**QoS (Quality of Service)** | 메시지 전송의 신뢰성 수준 설정 (0, 1, 2 레벨)

<br>

## MQTT의 특징
* **경량 프로토콜:** 최소한의 네트워크 트래픽
* **항상 연결 유지:** 장기 연결 기반 통신 지원
* **빠른 반응성:** 실시간 데이터 전달 가능
* **저전력 소모:** 배터리 기반 기기에 적합
* **QoS 제공:** 신뢰성 있는 데이터 전송 설정 가능
* **확장성:** 수백만 개 디바이스 연결 가능

<br>

## MQTT의 주요 사용 사례
* 스마트 홈 (예: 조명, 온도 제어)
* 스마트 팩토리 (IoT 기반 생산 라인 모니터링)
* 자동차(텔레매틱스, 차량 상태 모니터링)
* 헬스케어 (웨어러블 기기 데이터 전송)
* 에너지 관리 (스마트 미터링)
* 농업 (스마트 팜, 원격 관개 시스템)

<br>

## MQTT vs HTTP 비교
항목 | MQTT | HTTP
-- | -- | --
**통신 방식** | 게시-구독 비동기 통신 | 요청-응답 동기 통신
**연결 유지** | 가능 (Persistent Connection) | 요청마다 연결
**대역폭 사용** | 매우 적음 | 상대적으로 많음
**메시지 크기** | 작음 | 큼
**실시간성** | 높음 | 낮음
**에너지 소모** | 적음 | 많음
**적용 분야** | IoT, M2M | 웹 애플리케이션


## 보안 이슈와 대책
* 문제:
    * 기본 MQTT는 암호화되지 않음 → 데이터 도청 위험
* 대책:
    * SSL/TLS 적용하여 데이터 암호화
    * 사용자 인증(Authentication) 추가
    * 권한 관리(Authorization) 설정
    * 브로커와 클라이언트 양쪽에 방화벽 설정

<br>

### 정리
> MQTT는 가볍고 빠른 실시간 통신을 가능케 하며, IoT 핵심 프로토콜 기술로 자리 잡음

<br>

# 실습
## 실습 1 (초음파 센서)
> 1초 간격으로 물체와 초음파 센서 사이의 거리가 출력
**준비물**
* ESP32
* ESP32 확장 쉴드
* 초음파 센서

**회로 연결**
![image](https://github.com/user-attachments/assets/9fea10f9-193d-4a60-b4ec-fdaafd67d00c)

**동작 설명**
* Trig 핀: 초음파 신호 송신 (Output)
* Echo 핀: 반사된 초음파 수신 (Input)
* 거리 계산: Echo 핀으로 들어오는 신호 시간을 측정하여 거리 계산


#### **실습 코드**
```
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

#### **실습 결과**
![image](https://github.com/user-attachments/assets/0b3d0103-d2b7-4718-aa6e-10baf432aed8)


## 실습 2 (초음파 센서 데이터 MQTT로 Publish)
**준비사항**
* 라이브러리 설치: `[PubSubClient by Nick O’Leary]` 설치

**주요 설정**
* WiFi 정보 설정: SSID, PASSWORD 수정
* MQTT 서버 주소 설정
* MQTT Client 객체 생성
* 고유한 Client ID 생성 후 서버 연결

**데이터 Publish**
* 초음파 센서 값을 "user1/esp32/ultra" 토픽으로 Publish

#### **실습 코드**
```
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}
```

#### **실습 과정**
1. 위 라이브러리 설치 후 코드에 ssid와 passward입력 후 업로드

2. MQTT Explorer 설치 후 실행

![image](https://github.com/user-attachments/assets/138af8e0-55b5-466a-99f4-bf6216648153)

3. Host에 `test.mosquitto.org` , port에 1883 입력 후 connect 후 결과 확인


#### **실습결과**
https://github.com/user-attachments/assets/18a892f8-175e-4ed5-9589-8fe97039db13




## 실습 3 (능동 부저 제어)
**준비물**
* ESP32
* ESP32 확장 쉴드
* 능동 부저

**회로 연결**
![image](https://github.com/user-attachments/assets/e5380429-c1e4-4de1-8a52-96dc6c7d4a13)


#### **실습 코드**
```
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
```

#### **실습 결과**
https://github.com/user-attachments/assets/efd19042-842c-42c1-b3cc-e671d5ec0fbd



## 실습 4 (능동 부저 제어, Subscriber 만들기)
>실습 3과 동일한 준비물과 회로 연결

**동작 설명**
* 능동 부저는 전기 신호만 주면 소리가 나는 장치
**MQTT Subscriber**
* 토픽: "user1/esp32/buzzer" 구독
* 콜백 함수 등록: 메시지 수신시 부저 켜기/끄기 제어


#### **실습 코드**
```
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "여기에_당신의_SSID_입력";
const char* password = "여기에_당신의_비밀번호_입력";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```

#### **실습 과정**
1. 위 코드에 ssid, passward 입력 후 업로드

![image](https://github.com/user-attachments/assets/f47fdd69-8a60-498d-b551-9024af9a5a83)

2. MQTT Explorer에서 Host와 port에 각각 `test.mosquitto.org`, `1883` 입력 후 connect

3. Topic에 `user1/esp32/buzzer`을 입력하고 0(꺼짐), 1(켜짐)을 입력해보며 결과 확인

#### **실습 결과**
https://github.com/user-attachments/assets/7b0ce412-0550-4e02-a26a-fa08be383b49

---
### 실습 이후
* SSID와 PASSWARD 일치하는 지, 회로 연결이 제대로 잘 되어있는 지 잘 확인해야 함.
* MQTT Explorer에서 Host와 port를 잘 확인하여 맞게 입력해야 함.
* MQTT Explorer로 실습하는 경우 결과를 확인할 때, `user1/esp32/ultra` 또는 `user1/esp32/buzzer`를 찾아 확인해야 함.
