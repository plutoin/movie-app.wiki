### ✔️ [Pills](https://getbootstrap.com/docs/5.1/components/navs-tabs/#pills)

- `nav` 클래스 추가 후 `nav-pills`라는 클래스를 추가적으로 연결
- `active`: 배경 색상이 채워지며 활성화
- `disabled`: 비활성화

```html
<ul class="nav nav-pills">
  <li class="nav-item">
    <a class="nav-link active" aria-current="page" href="#">Active</a>
  </li>
  <li class="nav-item">
    <a class="nav-link" href="#">Link</a>
  </li>
  <li class="nav-item">
    <a class="nav-link" href="#">Link</a>
  </li>
  <li class="nav-item">
    <a class="nav-link disabled">Disabled</a>
  </li>
</ul>
```

<br/>

### ✔️ [router-link](https://next.router.vuejs.org/guide/#router-link)

- a 태그를 대신하여 `router-link`를 사용할 수 있음
- 해당 페이지 접근 시 `router-link`에 작성된 내용에 맞게 클래스가 추가될 수 있는 구조
- `router-view`: 변경된 페이지 내용을 해당하는 `router` 컴포넌트에 출력
- 컴포넌트를 dash-case로 이용하는 것보다 pascal-case로 작성하면 (Vue 3 버전에서는 허용됨) 일반 태그와 컴포넌트 구분에 용이
- [Props](https://next.router.vuejs.org/api/#router-link-props)
    - `to`: 특정한 페이지의 주소를 명시하여 해당 페이지로 이동할 수 있도록 함
    - `active-class`: 페이지 접근 시 nav 부분에 router-link active라는 클래스가 자동으로 추가됨