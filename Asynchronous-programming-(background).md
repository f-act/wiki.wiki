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



### 24.2 The browser event loop 
Simplifyingly, each browser tab runs (in) a single process: the event loop. This loop executes browser-related things (so-called tasks) that it is fed via a task queue. Examples of tasks are:

간단하게도, 각각의 브라우져 Tab은 싱글 Process 안에서 동작합니다: event loop. 이 루프는 브라우져에서 task queue에 넣어진 소위 tasks 말하는 것들과 관련된 것들을 실행 합니다.  Task에 대한 예시들입니다:

1. Parsing HTML
(HTML 파싱)
2. Executing JavaScript code in script elements
(script 엘리멘트에 있는 자바스크립트 코드의 실행)
3. Reacting to user input 
(유저의 입력에 대해 반응하는것 : 클릭 이벤트 등)
4. Processing the result of an asynchronous network request(비동기 네트워크 요청에 대한 결과에 처리하는 것)

Items 2–4 are tasks that run JavaScript code, via the engine built into the browser. They terminate when the code terminates. Then the next task from the queue can be executed. The following diagram (inspired by a slide by Philip Roberts [1]) gives an overview of how all these mechanisms are connected.
Items 2–4는  브라우져에 내장된 엔진을 통해서 자바스크립트 코드를 동작하는 Task들입니다. 코드가 종료되면 Task들도 종료됩니다. 그러고 나서 queue로부터 다음 Task를 실행되게 합니다.   다음 다이어그램은 어떻게 그러한 메커니즘 연관에 대한 개요 입니다.


![event-loop](http://exploringjs.com/es6/images/async----event_loop.jpg)

The event loop is surrounded by other processes running in parallel to it (timers, input handling, etc.). These processes communicate with it by adding tasks to its queue.

이벤트 루프는 타이머들, 입력 핸들링 등과 같은 것을 병렬적으로 돌아가는 또 다른 프로세스에 둘러쌓여있다.

#### 24.2.1 Timers 
Browsers have timers. setTimeout() creates a timer, waits until it fires and then adds a task to the queue. It has the signature:

브라우져들은 timers 를 가진다. setTimeout()는 timer를 생성하고, 이것을 작동시킬 동안 대기하고,  queue에 task로 추가한다. setTimeout의 다음 시그니처를 가진다. 

    setTimeout(callback, ms)

After ms milliseconds, callback is added to the task queue. It is important to note that ms only specifies when the callback is added, not when it actually executed. That may happen much later, especially if the event loop is blocked (as demonstrated later in this chapter).

ms 밀리세컨드후, callback을 task queue에 추가한다. callback 함수를 추가될 때를 ms는 오로지 지정만 해주고 실제 실행 시점에 대한 것이 아님을 인지하는 것이 중요하다. 만약 이벤트 루프가 블럭될때 특히 후에 callback 발생할수도 있다.(이 챕터에 후에 설명한 것처럼)

setTimeout() with ms set to zero is a commonly used work-around to add something to the task queue right away. However, some browsers do not allow ms to be below a minimum (4 ms in Firefox); they set it to that minimum if it is.

setTimeout()의 ms 값을 0으로 하는 방식으로 곧바로 task queue에 추가되게 하는 방을 차선색으로 사용된다.
그러나, 몇몇 브라우져들은 최저한도 아래에서 ms를 지정하는 것을 허용하지 않는다.(Firefox는 4ms); 만약에 이것을 0로 해도 최소ms 값으로 세팅해버린다.



#### 24.2.2 Displaying DOM changes (DOM의 변화에 대한 화면표시하는 것)

For most DOM changes (especially those involving a re-layout), the display isn’t updated right away. “Layout happens off a refresh tick every 16ms” (@bz_moz) and must be given a chance to run via the event loop.

대부분의 DOM의 변화(특히 re-layout을 일으키는 것들) 때문에, 곧바로 display를 업데이트 하지 않는다. “Layout은 16ms마다 refresh tick이 발생합니다" 그리고 이벤트 루프를 통해서 변화가 일어나도록 해야합니다.

There are ways to coordinate frequent DOM updates with the browser, to avoid clashing with its layout rhythm. Consult the documentation on requestAnimationFrame() for details.

브라우저의 레이아웃의 리듬을 깨는것을 피하기 위해서, 브라우져에서의 빈번한 DOM 업데이트를 조정하는 방법입니다. requestAnimationFrame()에 대한 문서를 참고해라



#### 24.2.3 Run-to-completion semantics 
JavaScript has so-called run-to-completion semantics: The current task is always finished before the next task is executed. That means that each task has complete control over all current state and doesn’t have to worry about concurrent modification.

자바스크립트는 소위 run-to-completion semantics 불리우는 것을 가진다: 현재 Task는 항상 다음 task가 실행되기 전에 종료된다.
각각의 Task는 모든 현재 상태에 완전한 제어를 가지는 것을 의미하기 때문에  병행 변경에 대해서 걱정하지 않아도 된다.(동기적으로 동작함을 의미함)

Let’s look at an example:
자 여기 예를 보자
```js
setTimeout(function () { // (A)
    console.log('Second');
}, 0);
console.log('First'); // (B)
```
The function starting in line A is added to the task queue immediately, but only executed after the current piece of code is done (in particular line B!). That means that this code’s output will always be:

A 라인에서 taks queue에 즉시 추가되기 시작하고, 하지만 B 라인에서의 현재 코드의 부분이 완료된 후에야 실행된다. 이 코드의 결과는 항상 다음과 같다.  

```
    First
    Second
```