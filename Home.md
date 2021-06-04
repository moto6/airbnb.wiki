team-20의 airbnb 위키 페이지 입니다
## 글목록
[FE] [notion 링크](https://www.notion.so/airdnd-93baaf67ed4544d9a3b40d1aa4a7dab6)
- 1주차 회고
- [BE] 활동기록
- 활동기록😊
<br>
<br>

# API 목록

## 숙소관련

| 번호 | 구분                        | URL         | 메서드 | 서버 배포 링크 |
| ---- | ------------------- | ------------ | -------------- | ------ |
| 1    | 메인페이지 화면 구성 데이터    | /suggestions   | GET | http://3.35.226.74/suggestions |
| 2    | 숙소 정보 데이터 조회        |  /airbnb       | GET | http://3.35.226.74/airbnb        |
| 3    | 숙소 정보 데이터 추가       |  /airbnb       | POST |         |
| 4    | 좋아요 누른 > 숙소 데이터 조회  |  /airbnb/like  | GET |   http://3.35.226.74/airbnb/like     |
| 5    | 좋아요 누르기               |  /airbnb/like/{acmdId}  | POST |               |
| 6    | 좋아요 취소                |  /airbnb/like/{acmdId}  | DELETE |               |
| 7    | 숙소 예약              |   /booking    |    POST   |  |
| 8    | 숙소 예약 취소          |   /booking/{bookingId}   | DELETE       |  |
| 9    | 숙소 예약내역 조회       |   /booking/{bookingId}   | GET        |  http://3.35.226.74/booking/{bookingId} |
|     |                     |              |                |


### 1) 메인페이지 화면 구성 데이터
<details>
<summary> 펼치기/접기 </summary>
<div markdown="1">

```
{
	"recommendedDTOList": [{
		"cityName": "서울",
		"description": "차로 30분 거리",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/city/71e23854-a3c7-491c-b715-6e86233a293f.jpeg?raw=true"
	}, {
		"cityName": "인천",
		"description": "차로 1시간 거리",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/city/31e445ed-8b69-477b-aefd-d04dae6d0bb1.jpeg?raw=true"
	}, {
		"cityName": "의정부",
		"description": "차로 1시간 거리",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/city/558a403a-aeed-4829-83a6-c9b0ccf21866.jpeg?raw=true"
	}, {
		"cityName": "대구",
		"description": "차로 4시간 거리",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/city/f7736f4a-f8b9-4527-b46c-d0d8df856984.jpeg?raw=true"
	}, {
		"cityName": "대전",
		"description": "차로 2시간 거리",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/city/a0eb36e7-b468-4c5e-93b2-819e793563b2.jpeg?raw=true"
	}, {
		"cityName": "광주",
		"description": "차로 4시간 거리",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/city/087a8dff-a609-4084-86db-f45051c6f23a.jpeg?raw=true"
	}, {
		"cityName": "울산",
		"description": "차로 5시간 거리",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/city/76e5f1c6-a788-418c-a28b-f0ee29cffd41.jpeg?raw=true"
	}, {
		"cityName": "수원",
		"description": "차로 1시간 거리",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/city/a0eb36e7-b468-4c5e-93b2-819e793563b2.jpeg?raw=true"
	}],
	"themeDTOList": [{
		"title": "자연생활을 만끽할 수 있는 숙소",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/theme/7f254627-3922-4880-b8fa-545b8551117e.jpeg?raw=true"
	}, {
		"title": "독특한 공간",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/theme/36f53e61-db8d-403c-9122-5b761c0e4264.jpeg?raw=true"
	}, {
		"title": "집 전체",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/theme/7d82ca14-56e5-4465-8218-dcfa7d69b6ac.jpeg?raw=true"
	}, {
		"title": "반려동물 동반 가능",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/theme/10a63pet-6aff-4313-8033-1275cec83987.jpeg?raw=true"
	}]
}
```

</div>
</details>


### 2) 숙소 정보 데이터
<details>
<summary> 펼치기/접기 </summary>
<div markdown="1">

```
{
	"accommodationList": [{
		"id": 1,
		"title": "더 스위트 캐슬, 달콤한 휴식",
		"reviewRating": 55.0,
		"reviewCount": null,
		"charge": 75000,
		"badge": "",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/acmd/10.jpeg?raw=true",
		"like": true
	}, {
		"id": 2,
		"title": "교보문고 인접거리, 강남대로 중심 최고의 전망",
		"reviewRating": 165.0,
		"reviewCount": null,
		"charge": 96000,
		"badge": "",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/acmd/12.jpeg?raw=true",
		"like": true
	}, {
		"id": 3,
		"title": "스튜디오 오아시스 스위트(Studio Oasis Suite) 양재역 5분 거리",
		"reviewRating": 0.0,
		"reviewCount": null,
		"charge": 90190,
		"badge": "슈퍼호스트",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/acmd/3.jpeg?raw=true",
		"like": false
	}, {
		"id": 4,
		"title": "Private Comfy Studio - 2 Queen Beds",
		"reviewRating": 82.0,
		"reviewCount": null,
		"charge": 85220,
		"badge": "",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/acmd/4.jpeg?raw=true",
		"like": false
	}, {
		"id": 5,
		"title": "Kang-Nam_Cozy_Clean_Quiet",
		"reviewRating": 82.0,
		"reviewCount": null,
		"charge": 66800,
		"badge": "",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/acmd/5.jpeg?raw=true",
		"like": false
	}, {
		"id": 6,
		"title": "NEW)강남역1분! 알콜소독! 영화&커피 Healing House/Movie&Coffee",
		"reviewRating": 22.0,
		"reviewCount": null,
		"charge": 79167,
		"badge": "청결강화",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/acmd/6.jpeg?raw=true",
		"like": false
	}, {
		"id": 7,
		"title": "강남,역삼역 15분 넓어요 자가격리불가능Gangnam St.15min wide spaceⅡ",
		"reviewRating": 51.0,
		"reviewCount": null,
		"charge": 53707,
		"badge": "",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/acmd/7.jpeg?raw=true",
		"like": false
	}, {
		"id": 8,
		"title": "3 Mins Gangnam STN *Twin Bed* 주차불가*",
		"reviewRating": 34.0,
		"reviewCount": null,
		"charge": 52567,
		"badge": "",
		"image": "https://github.com/d-h-k/airbnb/blob/dev-BE/images/acmd/8.jpeg?raw=true",
		"like": true
	}],
	"searchConditions": {
		"location": null,
		"checkin": null,
		"checkout": null,
		"adults": null,
		"children": null,
		"infants": null
	}
}

```

```
"searchConditions": {
		"location": null,
		"checkin": null,
		"checkout": null,
		"adults": null,
		"children": null,
		"infants": null
	}
```

- 위 searchConditions 은 쿼리스트링 입력을 메아리(에코)해줌
```
@RequestParam(required = false) String location
@RequestParam(required = false) String checkin
@RequestParam(required = false) String checkout
@RequestParam(required = false) Integer adults
@RequestParam(required = false) Integer children
@RequestParam(required = false) Integer infants

```
</div>
</details>


### 인증관련

| 번호 | 메서드 | 구분 | URL  |
| ---- | ------ | ---- | ---- |
| 1    | Get    |      | /auth/github/callback     |
| 2    |        |      | /auth/github     |
| 3    |        |      | /auth     |



# 끝

### 복붙템플릿
<details>
<summary> 펼치기/접기 </summary>
<div markdown="1">
```


```
</div>
</details>
