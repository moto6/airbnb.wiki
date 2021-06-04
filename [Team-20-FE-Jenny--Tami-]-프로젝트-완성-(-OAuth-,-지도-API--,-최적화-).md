# Intro
안녕하세요 Team-20 의 FE 멤버 Jenny 와 Tami 입니다.
이번주 열심히 구현하여 프로젝트를 마무리 하게 되었고, 추가 기능은 구현하지 못했지만 **공부하면서** 진행해 뿌듯한 프로젝트였습니다.
![화면 기록 2021-06-04 오후 5 36 40 mov](https://user-images.githubusercontent.com/71919983/120776055-c5bc9400-c55e-11eb-9c5e-68c032966751.gif)

# Done
- React Router match params이용한 data 전달
- reservation 페이지 데이터 파싱
- kakaoMap API 불러오기 완료
- reservation 페이지 UI 완성
- `PayModal`숙소예약 모달 완성
- OAuth 로그인 기능 구현
- 로그인 상태에 따른 CSS 구현
- `Loader` 로딩페이지 구현 (material-UI 적용)
- 로그인 상태에 따른 사용자 github profile사진 띄우기, 로그아웃 띄우기

#질문 
### 질문1 
![image](https://user-images.githubusercontent.com/71919983/120775210-f64ffe00-c55d-11eb-84bc-17d89a8c770d.png)

서로 다른 Router로 정보를 넘겨줄 때 App 에서 Route `<path>` 로 넘겨주고 사용컴포넌트에서 `<Link to>`로 넘겨주었는데 해당 라우터 간 데이터 전달방법이 괜찮은지, 실제로는 어떤 방식이 많이 사용되는지 궁금합니다.  

코드 [SearchBtn.jsx](https://github.com/d-h-k/airbnb/blob/dev-FE/FE/airbnb-fe/src/components/Atoms/Search/SearchBtn/index.jsx) , [App.jsx](https://github.com/d-h-k/airbnb/blob/dev-FE/FE/airbnb-fe/src/App.js). 

### 질문2

```jsx
//API.js

const API = {
  get: {
    home: () => handleFetch(`${END_POINT}/suggestions`),
    room: () => handleFetch(`${END_POINT}/airbnb`),
  },
};

const handleFetch = async (...param) => {
  const fetchData = await (await fetch(...param)).json();

  if (fetchData.statusCode >= 400 || fetchData.body === null)
    throw new Error('Fetch Error');
  return fetchData;
};
export default API;
```

```jsx
//RoomTour.jsx

const [homeData, setHomeData] = useState();
  useEffect(() => {
    API.get.home().then((res) => setHomeData(res.themeList));
  }, []);
```

fetch요청을 보낼 때 handleFetch에서 fetchData를 반환할 때 저는 저희의 데이터가 바로 리턴되길 바랬는데, 프라미스 fulfilled가 리턴이 돼서.... 왜 그런지 모르겠습니다 ㅠ. 그래서 .then()을 통해 setData를 해줬는데 왜인지 알고싶습니다!

---
---


오늘도 감사합니다 리뷰어님 ~✧(∩^o^)⊃━☆