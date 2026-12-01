## 내가 맡은 것: 회원 인증과 신고 관리

맛.Zip은 5명이 2025년 3월부터 4월까지 약 3주 반 동안 만든 맛집 지도와 리뷰 웹입니다. 저는 팀장을 맡았고, 회원 인증과 신고 관리 기능을 화면부터 서버까지 만들었습니다.

- 처음 패키지 골격을 만들어 도메인 10개의 자리와 보안 설정 파일을 잡고, 팀원마다 맡을 기능을 나눴습니다.
- 첫 로그인 구현은 로그인한 사용자를 세션에 직접 넣고 비밀번호를 평문으로 비교했습니다. 닷새 뒤 이 구현을 Spring Security 폼 로그인으로 바꾸고, 가입할 때 비밀번호를 BCrypt로 암호화해 저장하도록 했습니다. 주소마다 들어갈 수 있는 역할도 보안 설정에 정했습니다. /user/** 는 일반 회원, /business/** 는 사업자, /admin/** 는 관리자만 들어갑니다.
- 사업자가 고객 리뷰를 신고하면 그 리뷰의 신고 수가 오르고, 리뷰를 쓴 유저의 신고 수에 합쳐집니다. 관리자는 신고된 리뷰를 숨기거나 다시 보이게 할 수 있고, 신고된 유저의 계정을 정지할 수 있습니다. 계정을 정지하면 그 유저의 리뷰가 모두 숨겨집니다.
- 식당 목록과 상세 화면에 북마크 여부를 보여 주려고 팀원이 만든 식당 컨트롤러에 북마크 조회를 더했고, 리뷰 신고는 팀원의 리뷰 답변 컨트롤러에 붙였습니다.
- 팀 프로젝트가 끝난 뒤 개인 저장소에서 코드를 다시 봤습니다. 팀 버전에는 정지된 계정의 로그인을 막는 단계가 없어서, 로그인할 때 정지 여부를 확인하고 정지 문구를 보여 주도록 더했습니다. 관리자 신고 리뷰 목록이 화면에 나오지 않던 오류도 고쳤습니다.

사용 기술: Java 17, Spring Boot 3.4.3, Spring Security, Spring Data JPA, Thymeleaf, MySQL, JavaScript

### 맡은 기능

| 기능 | 내용 | 커밋 | 주요 파일 |
|:--|:--|:--|:--|
| 회원가입과 아이디 중복 확인 | 일반 회원과 사업자 가입, 가입 전 아이디 중복 확인, 비밀번호 BCrypt 암호화 저장 | [5d90994](https://github.com/studentwansu/matzip/commit/5d9099492c) [c0527ed](https://github.com/studentwansu/matzip/commit/c0527edf56) [8cbcfca](https://github.com/studentwansu/matzip/commit/8cbcfca4d3) | [SingupController.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/controller/SingupController.java), [UserRegistrationService.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/service/UserRegistrationService.java), [UserIdCheckController.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/controller/UserIdCheckController.java) |
| 로그인과 권한 | Spring Security 폼 로그인, 역할별 첫 화면 이동, 주소별 역할 선언, 로그인하지 않은 요청 막기 | [c0527ed](https://github.com/studentwansu/matzip/commit/c0527edf56) [a1e143f](https://github.com/studentwansu/matzip/commit/a1e143f384) [ea4650a](https://github.com/studentwansu/matzip/commit/ea4650a093) | [SecurityConfig.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/config/SecurityConfig.java), [CustomUserDetailsService.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/service/CustomUserDetailsService.java), [LoginSuccessHandler.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/service/LoginSuccessHandler.java) |
| 비밀번호 재설정 | 본인 확인 후 모달에서 새 비밀번호 입력, 화면 유효성 검사 | [599526f](https://github.com/studentwansu/matzip/commit/599526f6f7) [4ca0217](https://github.com/studentwansu/matzip/commit/4ca02178de) | [PasswordController.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/controller/PasswordController.java), [PasswordResetService.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/service/PasswordResetService.java) |
| 회원정보 수정 | 일반 회원과 사업자 정보 수정, 유효성 검사 | [0904ccf](https://github.com/studentwansu/matzip/commit/0904ccf4da) [e0ff6a7](https://github.com/studentwansu/matzip/commit/e0ff6a7918) | [UpdateUserController.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/controller/UpdateUserController.java), [UpdateBusinessController.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/controller/UpdateBusinessController.java) |
| 북마크 | 식당 북마크 추가와 해제, 내 북마크 목록, 식당 목록과 상세에 북마크 여부 표시 | [686d6aa](https://github.com/studentwansu/matzip/commit/686d6aacbe) [1f5a4f9](https://github.com/studentwansu/matzip/commit/1f5a4f9db9) [74b9603](https://github.com/studentwansu/matzip/commit/74b9603b8e) | [BookmarkController.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/bookmark/Controller/BookmarkController.java), [BookmarkService.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/bookmark/service/BookmarkService.java) |
| 리뷰 신고 | 사업자가 고객 리뷰를 신고하면 리뷰 신고 수를 올리고 유저 신고 수에 합침 | [c92335d](https://github.com/studentwansu/matzip/commit/c92335d138) [6f598c3](https://github.com/studentwansu/matzip/commit/6f598c373f) | [ReviewAnswerController.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/review/controller/ReviewAnswerController.java), [UserReportSyncService.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/report/service/UserReportSyncService.java) |
| 신고된 리뷰 관리 | 관리자용 신고 리뷰 목록과 상세, 숨김과 해제, 숨긴 리뷰는 식당 상세에서 제외 | [b535469](https://github.com/studentwansu/matzip/commit/b535469413) [3668a00](https://github.com/studentwansu/matzip/commit/3668a00c28) | [ReportController.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/report/controller/ReportController.java), [ReportService.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/report/service/ReportService.java) |
| 신고된 유저 관리 | 관리자용 신고 유저 목록과 상세, 계정 정지와 해제, 정지하면 그 유저 리뷰 숨김 | [6f598c3](https://github.com/studentwansu/matzip/commit/6f598c373f) [6efb2e1](https://github.com/studentwansu/matzip/commit/6efb2e1b0b) | [ReportedUserDetailController.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/report/controller/ReportedUserDetailController.java), [ReportedUserDetailService.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/report/service/ReportedUserDetailService.java) |
| 개인 저장소에서 고친 것 | 정지 계정 로그인 차단과 정지 문구 표시, 관리자 신고 리뷰 목록이 나오지 않던 오류 수정 | [13414a7](https://github.com/studentwansu/matzip/commit/13414a7ed7) [39fa945](https://github.com/studentwansu/matzip/commit/39fa945baa) | [CustomAuthFailureHandler.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/service/CustomAuthFailureHandler.java), [CustomUserDetailsService.java](https://github.com/studentwansu/matzip/blob/master/src/main/java/com/ezen/matzip/domain/user/service/CustomUserDetailsService.java) |

내 커밋 모아 보기: [커밋 목록](https://github.com/studentwansu/matzip/commits?author=studentwansu)

## 프로젝트 소개
<img src="./images/25.png" width="900">

## 프로젝트 개요
<img src="./images/26.png" width="900">

## 아키텍처
<img src="./images/27.png" width="900">

## 기술 스택
<img src="./images/28.png" width="900">

## WBS 
<img src="./images/29.png" width="900">

## 요구사항 분석 
<img src="./images/30.png" width="900">

## 요구사항 분석
<img src="./images/31.png" width="900">

## 요구사항 분석
<img src="./images/32.png" width="900">

## DB 설계
<img src="./images/33.png" width="900">

## 피그마
<img src="./images/34.png" width="900">

## 담당 역할
<img src="./images/35.png" width="900">

## 담당 기능 화면들
<img src="./images/36.png" width="900">

<img src="./images/37.png" width="900">

<img src="./images/38.png" width="900">

<img src="./images/39.png" width="900">

## 트러블슈팅: 인증 로직 개선
<img src="./images/40.png" width="900">

## 트러블슈팅: 인가 방식 개선
<img src="./images/41.png" width="900">

## 트러블슈팅: 세션/컨텍스트 구조 개선
<img src="./images/42.png" width="900">

## 트러블슈팅: 세션 매니저 개선
<img src="./images/43.png" width="900">

## 프로젝트 회고
<img src="./images/44.png" width="900">

## 실행에 필요한 환경변수
값은 저장소에 넣지 않습니다. 실행 환경(셸 또는 IDE 실행 설정)에 아래 이름으로 넣어 주세요. 하나라도 없으면 애플리케이션이 시작되지 않습니다.

| 이름 | 용도 |
|:--|:--|
| `DB_URL` | MySQL 접속 주소(jdbc 형식) |
| `DB_USERNAME` | DB 사용자 이름 |
| `DB_PASSWORD` | DB 비밀번호 |
| `OPENWEATHER_API_KEY` | OpenWeatherMap API 키(서버가 `/weather/current`에서 사용) |

테이블을 자동으로 만들지 않는 설정(`ddl-auto: none`)이고 저장소에 스키마 SQL 파일이 없어, 실행하려면 DB 테이블을 따로 만들어야 합니다.
