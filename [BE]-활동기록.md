# 1주차 월요일
- 프로젝트 initialize
- 어떠한 기능이 들어갈지 회의
> 회의록(접어보기)
```
# 구현해야 할 기능

- 마이페이지
- 메인페이지 보여주기

# 공부해야할 기능

- JDBC 템플릿, DAO 공부!
- 배포공부 VPC 나누기
- 우선순위 1) 카카오지도 API
- 우선순위 2) 오어쓰, 로그인// ㅁ 기능

# 일정

- 2주차까지는 기능완성하고, 3주차에 퀄리티업업
- 금요일날 무적권 pr날리고
- 매주 화요일 pr!
  - 만약 어려우면 다음주 화요일에 꼭 날리기

# 배포

- 배포는 꼭 같이 해보기
  - 배포할때 로빈 드라이버, 동이 네이게이터!
  - api 제공되는 서버가 완성되는 시점에 바로
- 3번째 VPC 설정하고 퍼블릭이랑 프라이빗 나누고, 크론탭돌리기
  - 슬랙에 배포 메시지 보내기
  - Accommodation

# 유저 시나리오

1) 조건을 넣고 검색

  - 숙서 정보 검색get요청 메서드 만들기

2) 조건에 맞는 숙소 보여주기

  - 숙소 리스트를 DTO로 쏴주기 get

  - AccommodationSummary 클래스

```java
지도에서의 위치
int 별점
int 후기 갯수
string 타이틀(제목)
int 1박 가격
string뱃지 ( 더 낮아진 요금/ 슈퍼호스트 )
string 이미지 url
boolean 좋아요 누른 숙소?
```

  - AccommodationSummary 클래스 * N개 짜리 리스트(배열)

[지도???](https://www.notion.so/d8ea13694bd34c9f811c637a3f20f4f8) 

- d

  - Accommodation 클래스

```java
AccommodationSummary 클래스

```

- d

3) 숙소 예약 정보 받아서 예약해주기

  - post로 체크인,체크아웃, 성,유,영, 가격, →> 리턴으로는 숙소 예약확인 페이지

4) 숙소 예약확인 DTO 
```

<br>
-------
<br>

# 1주차 화요일
- 한일
```
- 데이터베이스 접근기술 학습(JDBC templete)
- DTO 설계
  - 테마 숙소 제안(suggestion) DTO
  - 추천 숙소 제안(suggestion) DTO
  - 숙소(Accommodation) DTO
- 백엔드 개발 프로세스 확립
  - 1) DTO 설계
  - 2) 데이터베이스 설계
  - 3) 코딩
```
- 할일(수요일 쉬고 목요일)
```
- 카카오 지도 api
- (동) JDBC templete 추가학습
```
