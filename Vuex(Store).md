### ✔️ [Vuex](https://vuex.vuejs.org/kr/#vuex%E1%84%80%E1%85%A1-%E1%84%86%E1%85%AE%E1%84%8B%E1%85%A5%E1%86%BA%E1%84%8B%E1%85%B5%E1%86%AB%E1%84%80%E1%85%A1%E1%84%8B%E1%85%AD)

- Vue에서는 기본적으로 부모와 자식, 상위와 하위 요소들만 데이터를 서로 교환할 수 있고, 형제 요소들 간에는 제한이 있음
- Vuex는 이와 같은 경우를 위해 사용하는 중앙 집중화된 상태 패턴 라이브러리
- 데이터를 한 곳에 몰아서 처리해 주는 공식 라이브러리

#### 설치

```bash
npm i vuex@next
```

<br/>

<img width="600" src="https://user-images.githubusercontent.com/66389585/149818381-f18b59a4-a1f5-45fe-984b-2714ea1b6cfe.png">

#### 구분

- 최상위 컴포넌트: App.vue
- Home, Movie, About 페이지로 프로젝트를 구분
- `Home`: Headline, Search, MovieList 컴포넌트 활용 중
- `MovieList`: 데이터를 기반으로 MovieItem을 반복 출력

<br/>

<img width="600" src="https://user-images.githubusercontent.com/66389585/149818402-28c5d0ea-6923-4369-8f13-b9db0c102f8b.png">
<img width="600" src="https://user-images.githubusercontent.com/66389585/149818403-0772ba95-48aa-4ac5-9c85-5e62d8585bdd.png">

#### 전달 방식

- `Props`: 부모 컴포넌트에서 자식 컴포넌트로 데이터를 전송할 때
    - Home → MovieItem 데이터 전송해야 할 경우 두 번의 작업 필요
- `Provide` / `Inject`: 상하위 컴포넌트 관계에서 데이터 전송할 때 특정 컴포넌트 거치지 않고 바로 전송
    - Search → MovieList 데이터 전송해야 할 경우 Search → Home → MovieList 순으로 전달해야 함
    - 중간에 거쳐야 할 매개체 컴포넌트가 많아질수록 번거로워짐
- 이러한 경우를 위해 중앙 집중식 상태 라이브러리 Vuex(Store) 사용

<br/>

<img width="600" src="https://user-images.githubusercontent.com/66389585/149818406-893a85b3-f9e0-46ad-a152-d1b0dbe9cc04.png">

#### Vuex(Store) 전달 방식

- 데이터를 중앙 집중화하여 관리할 수 있는 장소(Store)를 만들게 됨
- 다이렉트로 해당 컴포넌트 데이터를 연결하여 사용할 수 있게 함
- 하나의 중간 매개체를 통해 프로젝트 안의 어떠한 컴포넌트에서도 데이터를 전달할 수 있다는 장점