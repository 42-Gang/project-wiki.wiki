## 서론

[refactor/17-di적용-및-dip준수](https://github.com/42-Gang/fastify-boilerplate/pull/20)에서 `DIP`준수와 `DI`적용을 위해 `awilix`를 적용하면서 javascript의 `this`는 다르게 동작한다는 것을 알게되었다. 굉장히 당황스러웠던 개념이라 글로 작성한다. 다른 언어에서의 this와 자바스크립트의 this는 동작 방식이 상당히 다르기 때문이다. 이번 글에서는 js에서의 this가 어떻게 동작하는지, 왜 다르게 동작하는지, 그리고 실무에서 어떻게 주의해서 사용해야 하는지 살펴보려고 한다.

## JavaScript에서의 this는 어떻게 동작할까?

자바스크립트의 `this`는 함수가 호출되는 방식에 따라 동적으로 결정된다. 호출 방법에 따라 `this`가 참조하는 대상이 달라진다. 

기본적인 규칙은 다음과 같다:
1. 일반 함수 호출에서의 `this`는 글로벌 객체(브라우저에서는 window, Node.js에서는 global)를 가리킨다.
2. 객체 메서드 호출 시 `this`는 **_해당 메서드를 호출한 객체_** 를 가리킨다.
3. 생성자 함수에서의 this는 **_새로 만들어진 인스턴스_** 를 가리킨다.
4. `call`, `apply`, `bind` 메서드를 이용하면 **_명시적으로 this를 지정_** 할 수 있다.
5. `화살표 함수`에서의 `this`는 자신만의 바인딩이 없고, **_주변 스코프의 this를 상속_** 받는다.

## 예시 코드로 살펴보는 this의 차이점

```javascript
// 일반 함수 호출
function normalFunction() {
  console.log(this);
}
normalFunction(); // 글로벌 객체 (브라우저에서는 window)

// 객체 메서드 호출
const obj = {
  method: function() {
    console.log(this);
  }
};
obj.method(); // obj를 가리킴

// 생성자 함수 호출
function Person(name) {
  this.name = name;
}
const person = new Person('John');
console.log(person.name); // John

// call, apply, bind를 이용한 명시적 바인딩
function greet() {
  console.log(`Hello, ${this.name}`);
}
const user = { name: 'Alice' };
greet.call(user); // Hello, Alice

// 화살표 함수
const arrowObj = {
  name: 'Arrow',
  method: function() {
    setTimeout(() => {
      console.log(this.name); // Arrow
    }, 100);
  }
};
arrowObj.method();
```

## this 사용 시 주의할 점

### 1. 콜백 함수에서의 this 문제

콜백 함수 내에서는 종종 의도하지 않은 객체를 참조하는 문제가 발생한다.

```javascript
const obj = {
  name: 'Callback',
  method: function() {
    setTimeout(function() {
      console.log(this.name); // undefined
    }, 100);
  }
};
obj.method();
```

이 문제는 화살표 함수나 .bind(this)를 사용하여 해결할 수 있다.

```javascript
// 화살표 함수 사용
setTimeout(() => console.log(this.name), 100);

// .bind(this) 사용
setTimeout(function() {
  console.log(this.name);
}.bind(this), 100);
```

### 2. 클래스 메서드에서의 this 문제

자바스크립트 클래스 메서드는 별도로 바인딩하지 않으면, 다른 컨텍스트에서 호출될 때 문제가 발생할 수 있다.

```javascript
class MyClass {
  constructor(name) {
    this.name = name;
  }

  greet() {
    console.log(`Hello, ${this.name}`);
  }
}

const obj = new MyClass('Class');
const greet = obj.greet;
greet(); // Hello, undefined
```

이 경우 클래스 생성자에서 바인딩하거나 화살표 메서드를 사용하면 된다.

```javascript
// 생성자에서 바인딩
constructor(name) {
  this.name = name;
  this.greet = this.greet.bind(this);
}

// 화살표 함수로 메서드 선언
greet = () => {
  console.log(`Hello, ${this.name}`);
};
```

## 결론

JS에서의 this는 함수가 호출되는 방식에 따라 동적으로 바뀌는 특성을 가지고 있습니다..! 

이제 다들, 당황은 절대 no~ no~ no~