<div align="center">

![SeolStudy — Learning plans connected with mentoring](docs/seolstudy-hero.svg)

# 설스터디 Backend

**멘티가 오늘의 과제를 제출하면, 멘토가 풀이를 확인하고 피드백을 남기는 수능 학습 코칭 플랫폼**

제4회 Blaybus MVP 개발 해커톤 · 약 10일 · 백엔드 기여자 5명

[![Status](https://img.shields.io/badge/status-hackathon_MVP-2563eb?style=flat-square&labelColor=172554)](#프로젝트-상태)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)](#기술-스택)
[![Java](https://img.shields.io/badge/Java-17-000000?style=flat-square&logo=openjdk&logoColor=white)](#실행-방법)
[![License](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square&labelColor=172554)](LICENSE)

[프론트엔드](https://github.com/Team-Wego/SeolStudy-FE) · [팀과 기여](#팀과-기여) · [API 안내](#api-확인) · [실행 방법](#실행-방법)

</div>

## 학습과 코칭 흐름

창업팀이 제안한 아이디어를 바탕으로 국어·영어·수학 학습을 관리하는 MVP를 만들었습니다. 멘토는 학생별 진행 상황과 피드백을 기다리는 과제를 대시보드에서 확인합니다.

| 단계 | 멘티 | 멘토 |
| --- | --- | --- |
| 계획 | 플래너에서 오늘 할 일을 확인합니다. | 학생별 목표를 정하고 학습지와 과제를 등록합니다. |
| 학습 | 공부 시간을 기록하고 풀이 이미지를 제출합니다. | 대시보드에서 제출 현황을 확인합니다. |
| 피드백 | 피드백을 읽고 채팅으로 질문합니다. | 풀이 이미지에 중요한 부분을 표시하고 의견을 남깁니다. |

## 팀과 기여

민태훈은 PM과 백엔드 개발을 겸했습니다. 팀과 함께 해커톤 기간에 구현할 기능의 우선순위를 정하고, 개발 일정 조율과 최종 발표를 맡았습니다.

여러 사람이 함께 구현한 기능은 각자 작성한 PR에서 변경 내용을 확인할 수 있습니다.

| 백엔드 기여자 | 주요 작업 | 병합된 PR |
| --- | --- | --- |
| [@rosieisor](https://github.com/rosieisor) | 학습 목표 관리, 피드백, 멘토 대시보드 | [목표 #11](https://github.com/Team-Wego/SeolStudy-BE/pull/11) · [피드백 #31](https://github.com/Team-Wego/SeolStudy-BE/pull/31) · [대시보드 #33](https://github.com/Team-Wego/SeolStudy-BE/pull/33) |
| [@HoodRyan](https://github.com/HoodRyan) | 실시간 채팅, 알림, 피드백 하이라이트 | [채팅 #19](https://github.com/Team-Wego/SeolStudy-BE/pull/19) · [알림 #34](https://github.com/Team-Wego/SeolStudy-BE/pull/34) · [하이라이트 #76](https://github.com/Team-Wego/SeolStudy-BE/pull/76) |
| [@ghi512](https://github.com/ghi512) | 과제 등록·수정·삭제, 할 일과 대시보드 조회 | [과제 #8](https://github.com/Team-Wego/SeolStudy-BE/pull/8) · [할 일 #24](https://github.com/Team-Wego/SeolStudy-BE/pull/24) · [대시보드 #27](https://github.com/Team-Wego/SeolStudy-BE/pull/27) |
| [@pilltong22](https://github.com/pilltong22) | 공부 시간 기록, 과목별 학습 현황, 과제 결과 업로드 | [공부 시간 #20](https://github.com/Team-Wego/SeolStudy-BE/pull/20) · [현황 #35](https://github.com/Team-Wego/SeolStudy-BE/pull/35) · [제출 #37](https://github.com/Team-Wego/SeolStudy-BE/pull/37) |
| [@taehuni](https://github.com/taehuni) · 민태훈 | 로그인, 회원 정보 조회·수정, 학생별 메모 조회·수정 (API 5개) | [로그인 #10](https://github.com/Team-Wego/SeolStudy-BE/pull/10) · [회원 정보 #22](https://github.com/Team-Wego/SeolStudy-BE/pull/22) · [메모 #48](https://github.com/Team-Wego/SeolStudy-BE/pull/48) |

## 구현 사례 · 학생별 메모를 저장한 뒤 다시 조회해야 할까?

멘토가 학생을 선택하면 `GET /members/{menteeId}/memo`로 해당 학생의 메모를 읽습니다. 같은 경로에 `PUT`으로 수정 내용을 보내면 서버는 **학생 ID, 이름, 변경된 메모**를 돌려줍니다. 조회와 수정의 응답 구조가 같아 화면에서는 다시 조회하지 않고 저장 결과를 표시할 수 있습니다.

[요청 처리](src/main/java/com/wego/seolstudybe/member/controller/MemberController.java) · [메모 조회와 수정](src/main/java/com/wego/seolstudybe/member/service/MemberService.java) · [응답 필드](src/main/java/com/wego/seolstudybe/member/dto/MemoResponse.java)

<details>
<summary><b>회원 API 5개와 현재 요청 형식</b></summary>

| 기능 | 요청 | 입력 |
| --- | --- | --- |
| 로그인 | `POST /members/login` | 로그인 정보 |
| 회원 조회 | `GET /members/{id}` | 경로의 회원 ID |
| 회원 수정 | `PUT /members` | `memberId` 쿠키, multipart `request`와 선택 항목 `file` |
| 메모 조회 | `GET /members/{menteeId}/memo` | 경로의 학생 ID |
| 메모 수정 | `PUT /members/{menteeId}/memo` | 경로의 학생 ID와 본문의 `memo` |

회원 수정은 초기 구현 이후 [프로필 수정 #55](https://github.com/Team-Wego/SeolStudy-BE/pull/55)에서 변경되었습니다. 표는 현재 `develop` 브랜치 기준입니다.

</details>

## 프로젝트 상태

해커톤에서 구현한 백엔드 MVP입니다. 전체 기능을 실행하려면 외부 서비스 설정과 별도의 DB 초기화가 필요합니다.

<details>
<summary><b>구현 기능 전체 보기</b></summary>

- 멘토·멘티 로그인과 회원 정보·프로필·학생 관리 메모
- 멘토·멘티 과제 CRUD, 순서·상태·제출·이미지 관리
- 플래너 코멘트와 공부 시간 기록·과목별 학습 현황
- 학습 목표, 학습지 파일, 과제·플래너 피드백과 이미지 하이라이트
- 멘토 대시보드 요약과 피드백 대기 과제 조회
- STOMP/SockJS 기반 채팅방·메시지·읽음 상태
- AWS S3 파일 업로드·삭제·Presigned URL
- Firebase 토큰·푸시 알림과 과제 리마인더
- 공통 오류 응답과 Swagger/OpenAPI 설정

</details>

### 현재 한계

- 로그인은 저장된 비밀번호를 직접 비교하는 단순 MVP 방식이며 Spring Security·JWT가 적용되지 않음
- 여러 API가 경로·쿠키의 회원 ID를 사용하므로 운영 환경 수준의 인증·인가 검증이 필요함
- WebSocket 허용 Origin과 CORS 설정이 개발 환경 중심으로 구성됨
- Flyway/Liquibase 같은 DB 마이그레이션과 초기 데이터 스크립트가 없음
- MySQL, MongoDB, AWS S3, Firebase를 모두 준비해야 전체 기능 실행 가능
- 자동화 테스트는 Spring Context 로드 1건만 존재하며 외부 인프라가 없는 독립 테스트 환경은 없음

## 시스템 구성

```mermaid
flowchart LR
    FE[React Client] -->|REST API| API[Spring Boot]
    FE <-->|STOMP / SockJS| WS[WebSocket Chat]
    API --> MYSQL[(MySQL)]
    API --> MONGO[(MongoDB)]
    API --> S3[AWS S3]
    API --> FCM[Firebase Cloud Messaging]
    WS --> MONGO
```

## 도메인별 기능

| 도메인 | 주요 기능 | 저장 방식 |
|---|---|---|
| Member | 로그인, 회원 조회·수정, 프로필 이미지, 멘티 메모 | MySQL / JPA |
| Task | 과제·플래너·공부 시간·제출·학습 현황 | MySQL / JPA + MyBatis |
| Mentoring | 목표, 학습지, 피드백, 멘토 대시보드 | MySQL / JPA + MyBatis |
| Chat | 채팅방, 메시지, 읽음 상태, 미디어 조회 | MongoDB / WebSocket |
| Notification | 알림 목록·읽음·삭제, FCM 토큰, 리마인더 | MySQL / Firebase |
| File | S3 업로드·삭제, 다운로드용 Presigned URL | AWS S3 |

## API 확인

애플리케이션이 실행되면 Swagger UI에서 전체 요청·응답 형식을 확인할 수 있습니다.

```text
http://localhost:8080/swagger-ui/index.html
```

주요 경로는 다음과 같습니다.

| 경로 | 역할 |
|---|---|
| `/members` | 로그인, 회원 정보, 멘티 메모 |
| `/mentees/{menteeId}/tasks` | 멘티 과제 관리 |
| `/mentors` | 멘토 과제와 대시보드 |
| `/goals`, `/feedback` | 목표와 피드백 |
| `/chat/rooms`, `/chat/messages` | 채팅방과 메시지 조회 |
| `/ws/chat` | STOMP/SockJS 연결 엔드포인트 |
| `/notification` | 알림과 FCM 토큰 |
| `/files` | S3 파일 처리 |

## 실행 방법

### 요구 환경

- Java 17
- MySQL
- MongoDB
- AWS S3 Bucket과 접근 자격 증명
- Firebase 프로젝트와 Admin SDK 서비스 계정 파일

### 환경 변수

프로덕션 프로필은 다음 값을 환경 변수로 받습니다.

```text
SPRING_PROFILES_ACTIVE=prod
DB_URL=jdbc:mysql://localhost:3306/seolstudy
DB_USERNAME=...
DB_PASSWORD=...
MONGODB_URI=mongodb://localhost:27017/seol_study_chat
AWS_ACCESS_KEY=...
AWS_SECRET_KEY=...
FIREBASE_API_KEY=...
FIREBASE_APP_ID=...
FIREBASE_VAPID_KEY=...
FIREBASE_CONFIG_PATH=/absolute/path/to/firebase-adminsdk.json
```

`FIREBASE_CONFIG_PATH`는 Spring 외부 설정으로 기존 `firebase.config-path` 값을 덮어쓰기 위한 항목입니다. Firebase Admin SDK JSON과 모든 자격 증명은 Git에 커밋하지 않습니다.

```bash
git clone https://github.com/Team-Wego/SeolStudy-BE.git
cd SeolStudy-BE
./gradlew bootRun
```

Windows에서는 `gradlew.bat bootRun`을 사용합니다.

> 현재 저장소에는 DB 스키마 생성·시드 데이터가 별도 스크립트로 제공되지 않습니다. 실제 실행 전 엔티티 구조와 기존 운영 DB 구성을 함께 확인해야 합니다.

## 기술 스택

![Java](https://img.shields.io/badge/Java_17-000000?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.0.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-59666C?style=flat-square)
![MyBatis](https://img.shields.io/badge/MyBatis-DC382D?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![WebSocket](https://img.shields.io/badge/STOMP_·_SockJS-2563eb?style=flat-square)
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-F59E0B?style=flat-square&logo=firebase&logoColor=white)

## 프로젝트 구조

```text
src/main/java/com/wego/seolstudybe/
├── member/          # 로그인, 회원, 멘티 관리 메모
├── task/            # 과제, 플래너, 공부 시간
├── mentoring/       # 목표, 학습지, 피드백, 대시보드
├── chat/            # MongoDB 채팅과 WebSocket
├── notification/    # 알림, FCM, 리마인더
└── common/          # S3, 설정, 공통 오류 처리
```

## License

MIT License — 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
