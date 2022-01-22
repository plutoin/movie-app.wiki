`Promise`는 다음 중 하나의 상태를 가짐

- 대기(pending): 이행하거나 거부되지 않은 초기 상태
- 이행(fulfilled): 연산이 성공적으로 완료됨
- 거부(rejected): 연산이 실패함

#### 프로토타입

- `Promise.prototype.catch()`
- `Promise.prototype.then()`
- `Promise.prototype.finally()`

---

예제 1

- 동작
    1. `a`라는 함수가 실행되고 `setTimeout`을 통해 1초를 기다림
    2. A 출력 후 `resolve`에서 기다림 종료
    3. `await` 구문의 다음으로 넘어가 B 출력
- `async` `await`는 ECMAScript 2017(ES8) 버전 이후 기술, Promise는 ECMAScript 2015(ES6) 버전 이후에 나온 기술
    - `async`와 `await`가 훨씬 편리하지만 사용할 수 없는 경우 `catch`, `then`, `finally` 사용

```jsx
function a() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('A')
      resolve()
    }, 1000)
  })
}

async function test() {
  await a()
  console.log('B')
}
test()
```

<br/>

### ✔️ then

- 반환된 `Promise` 객체에 `then` 사용
- 임의의 `promise`라는 변수에 `a`를 할당
- `promise`에 `then`으로 콜백 함수를 추가하여 B 출력 콘솔 로그 작성 시 `a` 실행 다음 B 출력이 되는 동작을 보장 가능

```jsx
function a() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('A')
      resolve()
    }, 1000)
  })
}

async function test() {
  const promise = a()
  promise.then(() => {
    console.log('B')
  })
}
test()
```

- a가 실행되는 위치에서 `Promise`가 반환되는 것이기 때문에 따로 특정 변수에 담지 않아도 `then` 메소드를 실행할 수 있음

```jsx
function a() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('A')
      resolve()
    }, 1000)
  })
}
function test() {
  a().then(() => {
    console.log('B')
  })
}
test()
```

- 그러나 콜백 지옥과 같은 패턴이 발생할 수 있음

```jsx
function a() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('A')
      resolve()
    }, 1000)
  })
}
function b() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('B')
      resolve()
    }, 1000)
  })
}
function c() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('C')
      resolve()
    }, 1000)
  })
}
function d() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('D')
      resolve()
    }, 1000)
  })
}
function test() {
  a().then(() => {
    b().then(() => {
      c().then(() => {
        d().then(() => {
          console.log('Done!')
        })
      })
    })
  })
}
test()
```

- 메소드 체이닝 형태로 해결 가능

```jsx
function test() {
  a().then(() => {
    return b()
  }).then(() => {
    return c()
  }).then(() => {
    return d()
  }).then(() => {
    console.log('Done!')
  })
}
test()
```

```jsx
// 더 간결하게 작성
function test() {
  a()
    .then(() => b())
    .then(() => c())
    .then(() => d())
    .then(() => {
      console.log('Done!')
    })
}
test()
```

<br/>

### ✔️ reject

- `Promise` 콜백 내부에 로직이 정상적으로 실행될 수 없을 때 `resolve`처럼 호출해 줌
- `number > 4` 조건이 true일 경우에 로직을 처리하지 않겠다, 거부하겠다는 의미로 `reject` 호출
- resolve가 실행되는 것은 로직이 완료됐다는 이행이라는 개념으로 이해할 수 있고, reject이 실행되고 resolve가 실행되지 못하는 것을 거부라는 개념으로 이해 가능

```jsx
function a(number) {
  return new Promise((resolve, reject) => {
    if (number > 4) {
      reject()
    }
    setTimeout(() => {
      console.log('A')
      resolve()
    }, 1000)
  })
}
function test() {

}
test()
```

<br/>

### ✔️ catch

동작

1. `a`가 실행될 때 `number`의 값이 4보다 크면 reject, 크지 않으면 `resolve` 실행
2. `a`에서 2를 넣었으므로 `resolve` 실행
3. `then` 실행되며 Resolve! 출력

```jsx
function a(number) {
  return new Promise((resolve, reject) => {
    if (number > 4) {
      reject()
    }
    setTimeout(() => {
      console.log('A')
      resolve()
    }, 1000)
  })
}
function test() {
 a(2)
  .then(() => {
    console.log('Resolve!')
  })
  .catch(() => {
    console.log('Reject!')
  })
}
test()
```

동작

1. `a`에서 7을 넣었으므로 `number > 4`를 만족하며 reject 호출 후 Reject! 출력
2. `return` 키워드로 인해 밑의 로직 `setTimeout`은 동작하지 않음
    - 만약 `return` 키워드가 없을 경우에는 `setTimeout` 실행되며 1초 후에 A 출력

```jsx
function a(number) {
  return new Promise((resolve, reject) => {
    if (number > 4) {
      reject()
			return
    }
    setTimeout(() => {
      console.log('A')
      resolve()
    }, 1000)
  })
}
function test() {
 a(7)
  .then(() => {
    console.log('Resolve!')
  })
  .catch(() => {
    console.log('Reject!')
  })
}
test()
```

<br/>

### ✔️ finally

- 이름 그대로 마침내라는 뜻을 가지며 `then`이 실행되고 `catch`가 실행이 되지 않더라도 `finally`는 실행되고, `then`이 실행되지 않고 `catch`가 실행되더라도 `finally`는 실행
- 코드가 제대로 동작하든, 거부되든 가장 마지막에 실행할 내용으로 `finally` 메소드 사용

동작

1. `a`에서 1을 넣었으므로 `number > 4`를 만족하지 않아 A 출력
2. `resolve` 호출로 `then`에 의해 Resolve! 출력
3. `finally`에 의해 Done! 출력

```jsx
function a(number) {
  return new Promise((resolve, reject) => {
    if (number > 4) {
      reject()
      return
    }
    setTimeout(() => {
      console.log('A')
      resolve()
    }, 1000)
  })
}
function test() {
 a(1)
  .then(() => {
    console.log('Resolve!')
  })
  .catch(() => {
    console.log('Reject!')
  })
  .finally(() => {
    console.log('Done!')
  })
}
test()
```

<br/>

동일 코드를 `async`, `await`를 통해 작성

1. `number`가 1이므로 조건을 만족하지 않아 다음 코드 실행
2. 1초 후에 A 출력, `resolve` 호출로 `then`의 Resolve! 출력

```jsx
async function test() {
  await a(1)
  console.log('Resolve!')
}
test()
```

<br/>

a가 8일 때

- 콘솔에서 에러 발생
- 이유: a 함수 부분에서 로직이 거부되었으므로 내용을 정상적으로 처리할 수 없기 때문에 자바스크립트 에러 발생 및 이후 코드 동작 불가

```jsx
async function test() {
  await a(8)
  console.log('Resolve!')
}
test()
```

<br/>

### ✔️ try-catch문

- `try`: 에러가 발생할 수 있는 구문 작성
- `catch`: 에러 발생했을 시에 처리할 수 있는 구문 작성
- `finally`: 에러가 발생하지 않아 `catch` 부분이 동작하지 않더라도 실행, `try`에 해당하는 에러 발생하여 `catch`가 실행되더라도 실행
- 주석과 같은 내용

```jsx
async function test() {
//  a(1)
//   .then(() => {
//     console.log('Resolve!')
//   })
//   .catch(() => {
//     console.log('Reject!')
//   })
//   .finally(() => {
//     console.log('Done!')
//   })
 try {
  await a(8)
  console.log('Resolve!')
 } catch (error) {
  console.log('Reject!')
 } finally {
   console.log('Done!')
 }
}
test()
```