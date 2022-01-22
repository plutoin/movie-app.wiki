### ✔️ 콜백(callback)

예제 1

- 결과: 콘솔 확인 시 A B 순서로 출력
    - `b()` `a()` 순서로 호출할 경우 B A 순서로 출력
- 동기 방식: 코드 작성 순서대로 동작하는 것

```jsx
function a() {
	console.log('A')
}
function b() {
  console.log('B')
}
a()
b()
```

- 결과: B 출력 후 1초 뒤에 A 출력

```jsx
function a() {
  setTimeout(()=> {
    console.log('A')
  }, 1000)  // 1초(1000ms)
}
function b() {
  console.log('B')
}
a()
b()
```

<br/>

처리가 지연되는 로직이 있는 경우 비동기 처리 필요

- A가 지연되더라도 A B 순서대로 출력될 수 있도록 해 줌

예제 2

- `a` 함수 내부에서 `b`를 호출해 옴(함수를 인수처럼 사용)
- `a` 함수의 매개변수로 `callback` 지정
    - `callback`: 하나의 데이터처럼 사용되는 함수
    - `callback` 안으로 들어올 내용이 b를 실행하는 함수이기 때문에 A 출력 다음 B 출력
- 특정한 로직이 끝난 다음 새로운 로직이 시작하는 것을 `callback`을 통해 보장

```jsx
function a(callback) {
  setTimeout(()=> {
    console.log('A')
    callback()
  }, 1000)
}
function b() {
  console.log('B')
}
a(function () {
  b()
})
```

<br/>

예제 3

1. `a`에서 Hello A라는 데이터를 `str`에 할당 후 `callback`의 인수로 str을 넣음
2. `str`의 출처: `a`를 실행할 때 사용하는 `callback`의 매개변수
3. 콜백 함수에서 `event`로 `str`을 받음 → Hello A가 `callback`으로 들어감 → 콜백 함수의 `event`로 전달
4. 결과
    1. A가 먼저 출력
    2. Hello A가 `callback` 안으로 들어가 `event` 매개변수로 받아져 출력
    3. `b()` 호출 후 B 출력

```jsx
function a(callback) {
  const str = 'Hello A'
  setTimeout(() => {
    console.log('A')
    callback(str)
  }, 1000)
}
function b() {
  console.log('B')
}
a(function (event) {
  console.log(event)
  b()
})
```

5. 1초 후에 A가 먼저 출력된 후 B가 콜백 함수에 의해서 출력됨

```jsx
function a(callback) {
  setTimeout(() => {
    console.log('A')
    callback()
  }, 1000)
}
function b() {
  console.log('B')
}
a(function () {
  b()
})
```

<br/>

예제 4

- 결과: TypeError 발생 (`callback`이 함수가 아니라는 에러 발생)
- 이유: `b`를 통해 들어가는 내용이 아무것도 없기 때문에 `undefined`가 됨 `undefined`를 함수처럼 실행하려고 하니 함수가 아니기 때문에 동작하지 않음

```jsx
function a(callback) {
  setTimeout(() => {
    console.log('A')
    callback()
  }, 1000)
}
function b() {
  setTimeout(() => {
    console.log('B')
    callback()
  }, 1000)
}
a(function () {
  b()
})
```

- 해결: `b`에도 function을 추가하여 실행

```jsx
function a(callback) {
  setTimeout(() => {
    console.log('A')
    callback()
  }, 1000)
}
function b(callback) {
  setTimeout(() => {
    console.log('B')
    callback()
  }, 1000)
}
a(function () {
  b(function() {
    console.log('Done!')
  })
})
```

- 그러나 이러한 내용이 반복될 경우 콜백 지옥 문제 발생
- 점점 안쪽으로 파고드는 형태의 코드가 개미 지옥과도 같다 하여 콜백 지옥이라 칭함
- 기본적인 실행을 보장하고 그 다음에 처리해야 할 내용이 많아질수록 코드가 점점 깊어지며 관리하기가 어려워짐 → Promise 객체로 보완 가능

```jsx
function a(callback) {
  setTimeout(() => {
    console.log('A')
    callback()
  }, 1000)
}
function b(callback) {
  setTimeout(() => {
    console.log('B')
    callback()
  }, 1000)
}
function c(callback) {
  setTimeout(() => {
    console.log('C')
    callback()
  }, 1000)
}
function d(callback) {
  setTimeout(() => {
    console.log('D')
    callback()
  }, 1000)
}
a(function () {
  b(function() {
    c(function() {
      d(function() {
        console.log('Done!')
      })
    })
  })
})
```

<br/>

### ✔️ Promise 객체

예제 1

- A를 출력한 다음에 다른 코드가 실행하는 것을 보장하려면 `callback`을 사용했던 것처럼 `resolve` 사용
- `callback`의 위치를 `resolve`로 대체하면 됨

```jsx
function a() {
  // promise: 약속의 객체
  return new Promise(function (resolve) {
    setTimeout(function () {
      console.log('A')
      resolve()
    }, 1000)
  })
}
```

동작

1. `Promise` 생성자 함수로 기본적인 로직 정의
2. `Promise`의 콜백으로 가지고 온 `resolve` 매개변수를 실행을 보장하고 싶은 위치에서 호출
3. 생성자 함수로 만들어진 인스턴스가 `return` 키워드로 반환 = `Promise` 객체
4. `Promise`가 반환되면 그 자리에 `await` 키워드를 붙여 `resolve`가 실행될 때까지 기다려 줌
    1. `a`라는 함수가 실행되기 시작
    2. `resolve`가 호출되기 전까지 기다림
    3. 호출되면 그 다음 코드로 넘어감

```jsx
function a() {
  return new Promise(function (resolve) {
    setTimeout(function () {
      console.log('A')
      resolve()
    }, 1000)
  })
}
function b() {
  console.log('B')
}
async function test() {
  await a()
  b()
}
test()
```

<br/>
 
예제 2

1. `axios` 내부의 `get`은 `new Promise`가 만들어져 있고, 내부 로직을 통해 http에 정보를 요청한다는 내용 전송 
2. 응답받아져 올 때까지 로직 처리 대기
3. `res`가 Hello A 데이터를 받아 응답 후 `axios.get` 내부에서 실행 

```jsx
function a() {
  return new Promise(function (resolve) {
    setTimeout(function () {
      console.log('A')
      resolve('Hello A')
    }, 1000)
  })
}
function b() {
  console.log('B')
}
async function test() {
  const res = await axios.get()
  b()
}
test()
```

<br/>

예제 3

1. `test`라는 비동기 함수를 만들어서 기본적인 처리를 `await` 키워드로 기다릴 수 있도록 함
2. `a` 함수를 호출함
3. `a` 함수는 `new Promise` 내에서 1초 뒤에 로직이 처리된 후 `resolve` 매개변수 실행
4. `resolve` 매개변수가 실행될 때까지 기다렸다가 실행되고 나면 다음 코드로 넘어감
5. Hello A라는 데이터가 `await` 키워드의 왼쪽으로 반환되어 `res`에 담겨 출력
6. `b` 함수 실행되며 B 출력

```jsx
function a() {
  // promise: 약속의 객체
  return new Promise(function (resolve) {
    setTimeout(function () {
      console.log('A')
      resolve('Hello A')
    }, 1000)
  })
}
function b() {
  console.log('B')
}
async function test() {
  const res = await a()
  console.log('res:', res)
  b()
}
test()
```

<br/>

### ✔️ `Promise`와 `await`을 통한 콜백 지옥의 보완법

- `setTimeout`이 꼭 아니더라도 일정 부분에 처리 시간이 필요한 로직은 이처럼 처리 가능
- `axios`와 같은 네트워크를 기다려야 하는 로직이나 다음 실행 순서를 완벽하게 보장해야 하는 로직은 `Promise` 생성자 함수를 통해 `return` 키워드로 약속의 객체 반환 가능

```jsx
function a() {
  return new Promise(function (resolve) {
    setTimeout(function () {
      console.log('A')
      resolve('Hello A')
    }, 1000)
  })
}
function b() {
  return new Promise(function (resolve) {
    setTimeout(function () {
      console.log('B')
      resolve('Hello B')
    }, 1000)
  })
}
function c() {
  return new Promise(function (resolve) {
    setTimeout(function () {
      console.log('C')
      resolve('Hello C')
    }, 1000)
  })
}
function d() {
  return new Promise(function (resolve) {
    setTimeout(function () {
      console.log('D')
      resolve('Hello D')
    }, 1000)
  })
}
async function test() {
  await a()
  await b()
  await c()
  await d()
  console.log('Done!')
}
test()
```

- 아래와 같이 내용 출력도 가능

```jsx
async function test() {
  const h1 = await a()
  const h2 = await b()
  const h3 = await c()
  const h4 = await d()
  console.log('Done!')
  console.log(h1, h2, h3, h4)
}
```