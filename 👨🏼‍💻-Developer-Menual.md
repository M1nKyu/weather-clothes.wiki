# Github Message Convention
## 1. 커밋 메시지 포맷
- 커밋 메시지는 다음과 같은 형식을 따른다.

```php
<타입>: <작업내용>
<본문>
```
## 2. 타입
- feat: 새로운 기능 추가
- fix: 버그 수정
- docs: 문서 수정
- style: 코드 스타일 (공백, 포맷팅 등) 변경, 기능 변화 없음
- refactor: 코드 리팩토링 (기능 추가나 버그 수정 없음)
- perf: 성능 개선
- test: 테스트 추가 또는 수정
- chore: 기타 변경 사항 (빌드 작업, 패키지 매니저 설정 등)

## 3. 예시
- 기능 추가: `feat: Add user authentication feature`
- 버그 수정: `fix: Resolve crashing issue on user login`
- 문서 수정: `docs: Update README with installation instructions`
- 코드 스타일 수정: `style: Improve code formatting in main.py`
- 리팩토링: `refactor: Simplify the logic for user input validation`
- 성능 개선: `style: Improve code formatting in main.py`
- 테스트 추가: `test: Add unit tests for weather recommendation logic`
- 기타: `chore: Update package.json dependencies`


# Development Setup
## 1. 개발 환경 준비
- **Java 17 설치**: Java 17을 다운로드하고 설치합니다. [Oracle JDK](https://www.oracle.com/java/technologies/javase-jdk17-downloads.html) 또는 [OpenJDK](https://openjdk.java.net/)
- **IDE**: IntelliJ IDEA 또는 Eclipse
- **Database**: MySQL

## 2. MySQL 비밀번호 및 Api키 입력
### (1) MySQL 설정
- **`application.properties`을 수정**:
```properties
spring.application.name=weather-clothes
spring.datasource.url=jdbc:mysql://localhost:3306/project_weather-clothes
spring.datasource.username=root
spring.datasource.password=⭐이 곳에 커넥션 비밀번호를 입력합니다.⭐
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
### (2) Api Key 입력하기
- 사전에 [데이터 활용 신청]()을 통한 인증키 발급이 필요합니다.
- `com/software_engineering/weather_clothes/api/WeatherApiClient.java` 파일 수정
```java
public class WeatherApiClient {
    private final String serviceKey = "이 곳에 일반 인증키(Encoding)을 붙여넣습니다."; 
    ...
}
```
## 3. API 활용신청 및 데이터베이스 구성
### (1) API 활용 신청
- [공공 데이터 Github Message Convention
## 1. 커밋 메시지 포맷
- 커밋 메시지는 다음과 같은 형식을 따른다.

```php
<타입>: <작업내용>
<본문>
```
## 2. 타입
- feat: 새로운 기능 추가
- fix: 버그 수정
- docs: 문서 수정
- style: 코드 스타일 (공백, 포맷팅 등) 변경, 기능 변화 없음
- refactor: 코드 리팩토링 (기능 추가나 버그 수정 없음)
- perf: 성능 개선
- test: 테스트 추가 또는 수정
- chore: 기타 변경 사항 (빌드 작업, 패키지 매니저 설정 등)

## 3. 예시
- 기능 추가: `feat: Add user authentication feature`
- 버그 수정: `fix: Resolve crashing issue on user login`
- 문서 수정: `docs: Update README with installation instructions`
- 코드 스타일 수정: `style: Improve code formatting in main.py`
- 리팩토링: `refactor: Simplify the logic for user input validation`
- 성능 개선: `style: Improve code formatting in main.py`
- 테스트 추가: `test: Add unit tests for weather recommendation logic`
- 기타: `chore: Update package.json dependencies`


# Development Setup
## 1. 개발 환경 준비
- **Java 17 설치**: Java 17을 다운로드하고 설치합니다. [Oracle JDK](https://www.oracle.com/java/technologies/javase-jdk17-downloads.html) 또는 [OpenJDK](https://openjdk.java.net/)
- **IDE**: IntelliJ IDEA 또는 Eclipse
- **Database**: MySQL

## 2. API 활용신청 및 데이터베이스 구성
### (1) API 활용 신청
- [공공 데이터 포털](https://www.data.go.kr/index.do) 로그인 후 '**동네 예보**'를 검색합니다.
- 활용 신청을 통해 인증키를 발급받게 되며, 인증키는 [프로젝트 코드](https://github.com/M1nKyu/weather-clothes/wiki/%F0%9F%91%A8%F0%9F%8F%BC%E2%80%8D%F0%9F%92%BB-Developer-Menual#2-api-key-%EC%9E%85%EB%A0%A5%ED%95%98%EA%B8%B0-1)에 입력해야 합니다.


## 3. MySQL 비밀번호 및 Api키 입력
### (1) MySQL 설정
- **`application.properties`을 수정**:
```properties
spring.application.name=weather-clothes
spring.datasource.url=jdbc:mysql://localhost:3306/project_weather-clothes
spring.datasource.username=root
spring.datasource.password=⭐이 곳에 커넥션 비밀번호를 입력합니다.⭐
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
### (2) Api Key 입력하기
- 사전에 [데이터 활용 신청]()을 통한 인증키 발급이 필요합니다.
- `com/software_engineering/weather_clothes/api/WeatherApiClient.java` 파일 수정
```java
public class WeatherApiClient {
    private final String serviceKey = "이 곳에 일반 인증키(Encoding)을 붙여넣습니다."; 
    ...
}
```
