# 📌 Development Setup
## 1. 개발 환경 준비
- **Java 17 설치**: Java 17을 다운로드하고 설치합니다. [Oracle JDK](https://www.oracle.com/java/technologies/javase-jdk17-downloads.html) 또는 [OpenJDK](https://openjdk.java.net/)
- **IDE**: IntelliJ IDEA 또는 Eclipse
- **Database**: MySQL

## 2. API 활용신청 및 데이터베이스 구성
### (1) API 활용 신청
- [공공 데이터 포털](https://www.data.go.kr/index.do) 로그인 후 '**동네 예보**'를 검색합니다.
- 활용 신청을 통해 인증키를 발급받게 되며, 인증키는 [프로젝트 코드](https://github.com/M1nKyu/weather-clothes/wiki/%F0%9F%91%A8%F0%9F%8F%BC%E2%80%8D%F0%9F%92%BB-Developer-Menual#2-api-key-%EC%9E%85%EB%A0%A5%ED%95%98%EA%B8%B0-1)에 필수로 입력해야 합니다.
### (2) 데이터베이스 구성
> regionList.csv 파일은 공공 데이터 포털에서 제공받은 `기상청41_단기예보 조회서비스_오픈API활용가이드_격자_위경도.xlsx`에서 필요한 데이터만 추출하였음.
1. `regionList.csv` 파일을 다운합니다.
2. MySQL에서 새로운 스키마를 생성합니다. (이름: `project_weather-clothes`)
3. 아래 SQL문을 실행하여 Table을 생성합니다. (`region_list`)
```mysql
CREATE TABLE IF NOT EXISTS region_list (
    id INT AUTO_INCREMENT PRIMARY KEY,
    region VARCHAR(20),
    district VARCHAR(30),
    town VARCHAR(30),
    nx INT,
    ny INT
);
```
3. 좌측 메뉴에서 테이블명을 우클릭하여 `Table Data Import Wizard`를 클릭합니다.
4. `regionList.csv` 파일을 선택합니다.
5. Use existing table을 선택하여 테이블을 생성합니다.

## 3. 환경 변수 설정
- **`application.properties`을 수정합니다**:
> 사전에 [데이터 활용 신청]()을 통한 인증키 발급이 필요합니다.
```properties
spring.application.name=weather-clothes

spring.datasource.url=jdbc:mysql://localhost:3306/project_weather-clothes
spring.datasource.username=root
spring.datasource.password= ⭐MySQL 비밀번호 입력⭐
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

weather.api.key=⭐API인증키 입력⭐
```

# 📌 Start Application
## 1. 애플리케이션 실행하기
- `WeatherClothesApplication.java` 를 실행합니다.
#### 2. 기상청 API 정상 작동 확인하기
1. 애플리케이션을 실행합니다.
2. POSTMAN에서 아래와 같이 설정하여 요청합니다.
	1. POST 방식: `http://localhost:8080/weather/fetchData`
	2. 쿠키 설정: 
		1. `localhost`를 이름으로 도메인 추가
		2. 도메인에 두 쿠키 추가 (userNx, userNy) 
			- 예시(userNx): `userNx=65; Path=/; Expires=Tue, 04 Nov 2025 05:07:38 GMT;` 
	3. 쿠키 저장 후 Send 합니다.
1. 성공 시 `Weather data successfully stored!` 라는 문구를 확인할 수 있으며, `weather_data`테이블에 응답받은 데이터가 저장됩니다. 

