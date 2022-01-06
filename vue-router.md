vue router와 vue.js의 버전을 대응시켜야 함

- 사용하고 있는 vue 버전: 3
- vue의 기존 버전은 2이기 때문에 `vue@next`와 같은 의미로 vue-router 설치


### ✔️ [vue-router](https://next.router.vuejs.org/installation.html#direct-download-cdn) 설치

- 개발 의존성이 아닌 일반 의존성으로 설치할 것이므로 `-D` 플래그 사용하지 않음
- 프로젝트가 실제로 브라우저에서 동작할 때 함께 포함되어야 할 패키지를 설치할 때 일반 의존성으로 설치
- vue router는 페이지를 관리해 주는 용도로 사용되기 때문에 일반 의존성으로 설치

```bash
npm install vue-router@4
```

---

### main.js

- `import`를 이용하여 `router`라는 이름으로 routes 폴더 안의 index.js 파일을 사용할 것이라고 지정
- createApp에 적용하기 위해 메소드 체이닝으로 작성
- `use`: 특정 플러그인을 연결하기 위해 사용하는 메소드

```jsx
import router from './routes/index.js'

createApp(App)
  .use(router)
  .mount('#app')
```

---

Home.vue와 About.vue 파일 각각 `routes` 폴더 안에서 생성 후 아래와 같이 작성

```vue
// Home.vue
<template>
  <h1>Home!</h1>
</template>

// About.vue
<template>
  <h1>About!</h1>
</template>
```

---

### index.js

- 페이지를 관리해 주는 하나의 구성 파일이 됨
- 객체 구조 분해로 `createRouter`, `createWebHashHistory`를 `vue-router`에서 가져오도록 함
- `createRouter`를 실행한 결과를 `export default`를 통해 내보내기 함
    - main.js에서 `router`라는 이름으로 받아 내보냄

옵션

- `routes`: 페이지를 구분해 주는 옵션
    - `path`
        - `/`: 가장 메인 페이지로 이동하도록 함
        https://google.com 뒤에 /를 추가하여 https://google.com/을 입력할 경우 가장 메인 페이지로 이동할 수 있도록 함
        - `/about`: about 페이지에 접근하는 개념 생성
    - `component`
        - 메인 페이지로 접근했을 때 어떤 컴포넌트를 연결해서 사용할 것인지 작성
        - Home.vue와 About.vue 파일 가져와 각각의 알맞은 경로로 가 component로 연결
- `history`: Hash와 History 모드를 사용할 수 있으나 현재 프로젝트에서는 Hash 모드 사용
    - `createWebHashHistory`를 함수처럼 가지고 와 사용 가능
    - 특정 주소에 접근하기 위해 `#` 기호를 사용하여 접근하는 모드
        - ex: https://www.google.com/#/search
    - Hash 모드를 사용하지 않기 위해서는 History 모드를 사용해야 하나 이 경우 서버를 세팅해야 하므로 이 프로젝트에서는 우선적으로 Hash를 사용해 보는 것으로 함

```jsx
import { createRouter, createWebHashHistory } from 'vue-router'
import Home from './Home'
import About from './About'

export default createRouter({
  // Hash
  // https://google.com/#/search
  history: createWebHashHistory,
  // pages
  // https://google.com/
  routes: [
    {
      path: '/',
      component: Home
    },
    {
      path: '/about',
      component: About
    }
  ]
})
```

---

### App.vue

- `RouterView`라는 컴포넌트가 실행될 수 있도록 연결
- main.js가 동작하면 App.vue 파일이 createApp으로 연결되어 있기 때문에 가장 먼저 실행
    - vue-router 패키지에서 제공하는 전역화 `RouterView` 컴포넌트를 사용해 Home, About 페이지를 출력할 수 있음
    - 각각의 페이지는 `RouterView` 컴포넌트 영역에서 출력됨

```vue
<template>
  <RouterView />
</template>
```