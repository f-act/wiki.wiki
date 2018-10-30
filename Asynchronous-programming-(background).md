- 출처
[Asynchronous programming (background)](http://exploringjs.com/es6/ch_async.html)


## 24. Asynchronous programming (background) 
This chapter explains foundations of asynchronous programming in JavaScript. It provides background knowledge for the next chapter on ES6 Promises.

### 24.1 The JavaScript call stack(자바스크립트의 call stack)
When a function f calls a function g, g needs to know where to return to (inside f) after it is done. This information is usually managed with a stack, the call stack. Let’s look at an example.

함수 f는 함수 g를 호출할때, g는 동작이 완료된후에 F안에서 리턴되는 곳이 어딘지 알필요가 있다. 이러한 정보는 보통 call stack이라는 Stack으로 관리된다. 예시를 보자.

```js
function h(z) {
    // Print stack trace
    console.log(new Error().stack); // (A)
}
function g(y) {
    h(y + 1); // (B)
}
function f(x) {
    g(x + 1); // (C)
}
f(3); // (D)
    return; // (E)
```


Initially, when the program above is started, the call stack is empty. After the function call f(3) in line D, the stack has one entry:

초기에 위에서 프로그램이 시작될때, call stack은 비어있다. D라인에서 f(3) 함수 호출후에 , stack의 entry을 가진다:

* Location in global scope(전역 영역에서의 위치)

After the function call g(x + 1) in line C, the stack has two entries:

C 라인에서 함수 g(x+1) 호출후에 , stack은 2개의 entry를 가진다.

* Location in f(f 에서의 위치)
* Location in global scope(전역 영역에서 위치)

After the function call h(y + 1) in line B, the stack has three entries:

B 라인에서 h(y + 1) 함수를 호출후에, 스택은 3개의 entry를 가진다.

* Location in g(g의위치)
* Location in f(f의 위치)
* Location in global scope(전역영역에서의 위치)

The stack trace printed in line A shows you what the call stack looks like:

A 라인에서 stack trace는 당신이 호출한 Stack인 무엇인지를 출력한다.

```js
Error
    at h (stack_trace.js:2:17)
    at g (stack_trace.js:6:5)
    at f (stack_trace.js:9:5)
    at <global> (stack_trace.js:11:1)
```

Next, each of the functions terminates and each time the top entry is removed from the stack. After function f is done, we are back in global scope and the call stack is empty. In line E we return and the stack is empty, which means that the program terminates.

다음에, 각가의 함수들의 종료되고 매때마다 최상의 Entry부터 stack 으로부터 제거된다. f 함수가 완료된 후에, 우리는 글로벌 영역으로 되돌아오고, call stack이 비워진다. E 라인에서 우리는 리턴되고 스택은 비워진다. 이것은 프로그램의 종료를 의미한다.