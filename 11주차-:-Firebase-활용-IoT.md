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
```firebase init```
- `public` 폴더 설정 -> 여기에 웹사이트 파일 넣음
- 기존 Firebase 프로젝트와 연동

**3단계: 배포**
```firebase deploy```
- `public/index.html` 기준으로 전체 사이트가 Firebase Hosting으로 배포
- **결과:** `http://your-project-id.web.app` 주소에서 접속 가능

> 'Firebase Hosting'은 **배포**하는 플랫폼이다.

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

## 실습 2

## 실습 3

## 실습 4

## 실습 5





## 실습 이후

