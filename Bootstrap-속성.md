### ✔️ [Container](https://getbootstrap.com/docs/5.1/layout/containers/#how-they-work)

- XX-Large의 경우 뷰 포트가 1400이상일 경우 container라는 클래스 이용 시 안의 요소는 1320px인 상태에서 화면의 가운데에 위치함
- X-Large는 1400과 1200 사이에 있을 경우 가로 1140px 크기 + 가운데 정렬이라는 뜻
- 보통의 데스크탑은 X-Large / XX-Large 적용, 아이패드와 같은 태블릿은 Medium / Large, 아이폰이나 갤럭시와 같은 모바일에서는 Extra small / Small에 해당하는 크기로 반응형 제어
- 원하는 크기로 브레이크 포인트들을 지정할 수도 있음
- html의 `inner`와 비슷한 특징

<img src="https://user-images.githubusercontent.com/66389585/149185229-7a5b0f92-5a53-4fd6-87dc-49fb6df80d8b.png" width="700px" />

<br />
<br />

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

<br />

### ✔️ [Form Control](https://getbootstrap.com/docs/5.1/forms/form-control/#example)

- `input` 요소의 클래스가 `form-control`일 때 Bootstrap에서 제공하는 input 스타일 적용

```html
<input type="email" class="form-control" id="exampleFormControlInput1" placeholder="name@example.com">  
```

<br />

### ✔️ [Select Default](https://getbootstrap.com/docs/5.1/forms/select/#default)

- `select`와 `option` 태그를 통해 원하는 메뉴들 중 하나를 고를 수 있는 구조
- `form-select`라는 클래스를 통해 제공

```html
<select class="form-select" aria-label="Default select example">
  <option selected>Open this select menu</option>
  <option value="1">One</option>
  <option value="2">Two</option>
  <option value="3">Three</option>
</select>
```