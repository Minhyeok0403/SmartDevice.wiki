# 강의 내용 
### 1. Node-RED란?
>Node-RED는 데이터를 흐름(flow)처럼 시각적으로 처리하고, 다양한 장치나 서비스를 연결할 수 있는 플로우 기반 개발 도구로 IBM에서 개발되어 현재는 오픈소스 커뮤니티가 유지 및 확장하고 있다

* 플로우 기반 프로그래밍 (Flow-based programming): 데이터를 블록처럼 이어붙여서 처리 과정을 구성

     예: [센서 입력] → [처리 로직] → [결과 출력]

* 웹 브라우저에서 개발하므로 설치만 하면 손쉽게 사용 가능함


### 2. Node-RED 구조

구성 요소 | 설명
-- | --
**노드 (Node)** | 데이터를 처리하는 단위 (예: HTTP 요청, 함수 처리, 로그 출력 등)
**플로우 (Flow)** | 여러 노드를 연결해서 하나의 기능을 구현한 흐름
**워크스페이스** | 브라우저 상에서 플로우를 설계하는 캔버스 공간
**런타임** | Node.js 환경에서 실제로 실행되는 백엔드
**대시보드 (Dashboard)** | 사용자 인터페이스(UI)를 만들 수 있는 확장 기능


### 3. 기본 노드 소개

노드 이름 | 설명
-- | --
**inject** | 수동 또는 주기적으로 메시지를 발생시킴
**debug** | 메시지를 콘솔에 출력함 (디버깅용)
**function** | JavaScript로 로직 작성 가능
**http in/out** | REST API 구축 가능
**mqtt in/out** | MQTT 브로커와 통신 (IoT에 많이 사용)
**ui_노드들** | 대시보드에 버튼, 그래프, 슬라이더 등을 구성


### 4. 간단한 플로우 예제
**“주기적으로 시간 출력”**

1. inject 노드: 1초마다 트리거 발생 설정

2. function 노드: 현재 시간 추출
```
msg.payload = new Date().toLocaleTimeString();
return msg;
```

3. debug 노드: 출력 확인

    → 연결: inject → function → debug

### 5. 대표적인 활용 분야
* IoT
    * 센서로부터 데이터 수집

    * MQTT를 통해 디바이스 제어

* 자동화
    * 정해진 시간에 API 호출

    * 조건문 기반 이메일/문자 알림 전송

* 데이터 시각화
    * Node-RED Dashboard 플러그인 사용

    * 실시간 센서 값, 로그 표시 등

* 웹 API 서버
    * HTTP 요청 받아서 DB 저장, 다른 API 호출


### 6. 확장성
Node-RED는 npm으로 확장 가능:
```
cd ~/.node-red
npm install node-red-dashboard
npm install node-red-node-telegram
npm install node-red-contrib-modbus
```
* 예:
    * node-red-dashboard: UI 구성
    * node-red-node-telegram: 텔레그램 챗봇 만들기
    * node-red-contrib-modbus: 산업용 통신 프로토콜 연동


### 7. 실제 프로젝트 예시
* 예제 1) 온습도 센서 모니터링
    * sensor (MQTT in) → function (정리) → ui chart (그래프 표시)

    * 이상 온도일 경우: ui notification + email 알림

* 예제 2) 텔레그램 알림 시스템
    * http in 노드 → function → telegram sender

    * 특정 이벤트 발생 시 텔레그램으로 사용자에게 알림 발송

---
# 실습 내용
1. [Node.js](https://nodejs.org/en/) 홈페이지에 접속 후 다운로드 및 설치

2. cmd 실행 후 `npm install -g --unsafe-perm node-red` 입력하여 실행 후 node-red 입력하여 url 받기
<img src = "https://github.com/user-attachments/assets/7ea9df36-770d-4a4d-b3fa-ed9e0bf7af9a" height = 500>

3. 접속한 URL 주소 내에서 node-red 실습 진행

4. **노드 설정** 배포 및 실행

* **타임스탬프** - inject 노드
<img src = "https://github.com/user-attachments/assets/c9b45ca4-2e6e-4aad-9a97-34e669181275" width = "40%">
<img src = "https://github.com/user-attachments/assets/4ea4cf6f-9d0f-4754-afe7-5b8b058ba401" width = "40%">

* **인사** - inject 노드
<img src = "https://github.com/user-attachments/assets/5e038d8c-35b4-49fa-a11d-ab7d59367744" width = "40%">
<img src = "https://github.com/user-attachments/assets/04a48291-823a-4f4d-afc4-7bb79a2805f5" width = "40%">

* **인사 설명** - 메세지 객체
<img src = "https://github.com/user-attachments/assets/e0288a79-53dc-4965-8f7d-3ff8534a8bd6" width = "40%">
<img src = "https://github.com/user-attachments/assets/96b8f21d-0266-43f3-8284-0605fb7f5452" width = "40%">

![image](https://github.com/user-attachments/assets/7e890007-71a9-4176-9991-87a3dac45f57)

* **인사말 전하는 노드** - 메세지 객체 속성
<img src = "https://github.com/user-attachments/assets/df5818b9-7f6a-448e-a884-e0fd1980b36a" width = "40%">

![image](https://github.com/user-attachments/assets/c89cb5bd-7215-48cc-8769-41d947767279)

* **반말로 인사** - 함수 노드
<img src = "https://github.com/user-attachments/assets/07fb16f5-b60e-4fe1-b394-ee03734b8c59" width = "40%">
<img src = "https://github.com/user-attachments/assets/85dc6ba6-8f70-40f4-b4f5-febf80bdffae" width = "40%">

![image](https://github.com/user-attachments/assets/ba8ce57f-4dd5-44d9-83f3-b9bce634c365)

* **덧셈 처리** - 함수 노드
<img src = "https://github.com/user-attachments/assets/33052dea-df10-4f88-99a6-1159eb27bb94" width = "40%">
<img src = "https://github.com/user-attachments/assets/2ac8b1b4-1c5f-4de2-8ccb-f4a33afffac3" width = "40%">

![image](https://github.com/user-attachments/assets/33483c6e-58d7-4bf7-ad73-5eaa2ab1709e)


---
## 실습 이후
* 실습할 때 노드 설정하고 완료 후 배포해야 정상적인 실습이 가능함

* 실습 후 node-red를 사용해 더 나아가 무엇을 할 수 있는 지 찾아봄
* Node-RED 활용
1. 스마트홈 제어

    → 조명, 온도, 커튼 자동 제어

2. IoT 센서 연동

    → 센서 데이터 수집/시각화, 자동 알림

3. 자동화 봇 만들기

    → 텔레그램, 이메일, 슬랙 알림 시스템

4. API 서버 구축

    → REST API 만들고 외부 서비스 연결

5. 데이터 분석 & 대시보드

    → 실시간 그래프/표시, 조건별 이벤트 처리

6. 산업 제어 시스템

    → Modbus, PLC 연동, 이상 감지

7. AI/ChatGPT 연동

    → 자연어 처리 자동 응답 시스템