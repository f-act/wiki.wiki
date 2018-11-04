- 출처 및 참고

[Asynchronous programming (background)](http://exploringjs.com/es6/ch_async.html)

[how-js-works-inside-engine](https://joshua1988.github.io/web-development/translation/javascript/how-js-works-inside-engine/)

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

다음에, 각각의 함수들의 종료되고 매때마다 최상의 Entry부터 stack 으로부터 제거된다. f 함수가 완료된 후에, 우리는 글로벌 영역으로 되돌아오고, call stack이 비워진다. E 라인에서 우리는 리턴되고 스택은 비워진다. 이것은 프로그램의 종료를 의미한다.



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


#### 24.2.4 Blocking the event loop 
As we have seen, each tab (in some browers, the complete browser) is managed by a single process – both the user interface and all other computations. That means that you can freeze the user interface by performing a long-running computation in that process. The following code demonstrates that.

우리가 보았던 것처럼, 각각의 Tab(몇몇 브라우져들, 완전한 브라우져)은 싱글 프로세스에 의해서 관리된다. -( 각각의 유저 인터페이스와 모든 또다른 연산들). 만약 당신이 싱글 프로세스에서 장시간 연산을 동작하여 유저 인터페이스를 멈추게 할수있다. 다음 코드는 이것을 나타낸다.

```js
<a id="block" href="">Block for 5 seconds</a>
<p>
<button>This is a button</button>
<div id="statusMessage"></div>
<script>
    document.getElementById('block')
    .addEventListener('click', onClick);

    function onClick(event) {
        event.preventDefault();

        setStatusMessage('Blocking...');

        // Call setTimeout(), so that browser has time to display
        // status message
        setTimeout(function () {
            sleep(5000);
            setStatusMessage('Done');
        }, 0);
    }
    function setStatusMessage(msg) {
        document.getElementById('statusMessage').textContent = msg;
    }
    function sleep(milliseconds) {
        var start = Date.now();
        while ((Date.now() - start) < milliseconds);
    }
</script>
```

You can try out the code [online](http://rauschma.github.io/async-examples/blocking.html).

Whenever the link at the beginning is clicked, the function onClick() is triggered. It uses the – synchronous – sleep() function to block the event loop for five seconds. During those seconds, the user interface doesn’t work. For example, you can’t click the “Simple button”.

시작하려고 링크를 클릭하려고 할떄마다. 이 함수를 onClick()를 발생한다. 5초간 이벤트 루프를 막기위해서 동기적인 sleep() 를 사용했다. 5초 동안에, 유저 인터페이스는 작동하지 않는다. 예를들면, Simple button을 클릭할수 없다.

#### 24.2.5 Avoiding blocking 
You avoid blocking the event loop in two ways:
2가지 방법으로 이벤트 루프를 블록을 피하라:

First, you don’t perform long-running computations in the main process, you move them to a different process. This can be 
achieved via the Worker API.
첫쟤, 당신은 장기간 돌아가는 연산을 메인 프로세스에서 하지말고, 이것을 다른 프로세스에서 돌아가게 이동하라. 이것을 Worker API 통해서 달성할수 있다.

Second, you don’t (synchronously) wait for the results of a long-running computation (your own algorithm in a Worker process, a network request, etc.), you carry on with the event loop and let the computation notify you when it is finished. In fact, you usually don’t even have a choice in browsers and have to do things this way. For example, there is no built-in way to sleep synchronously (like the previously implemented sleep()). Instead, setTimeout() lets you sleep asynchronously.

2번째는 동기적으로 장시간의 연산시 결과를 기다리지 마라(워커 프로세스 안에서의 당신의 알고리즘, 네트워크 응답 등), 이벤트 루프와 함계 옳겨야 하고 , 연산이 끝난 후에 연산을 통지하도록 한다.
사실상, 우리는 보통 브라우져들 안에서 선택하지 선택하지 않는다. 
예를 들면 동기적으로 멈추도록 하는 것을 내장하지 않는 대신에  setTimeout()을 비동기적으로 sleep 하도록 한다.

The next section explains techniques for waiting asynchronously for results.

다음 섹션에서 비동기적으로 결과를 기다리는 방법에 대한 기술을 설명한다.

### 24.3 Receiving results asynchronously(비동기적으로 결과 받는법)

Two common patterns for receiving results asynchronously are: events and callbacks.
비동기적으로 결과를 받기위한 2가지 패턴은: 이벤트와 콜백이다.

#### 24.3.1 Asynchronous results via events(이벤트를 통한 비동기적인 결과)

In this pattern for asynchronously receiving results, you create an object for each request and register event handlers with it: one for a successful computation, another one for handling errors. The following code shows how that works with the XMLHttpRequest API:

비동기적인 결과를 받깅 위한 이 패턴에서는, 각각의 요청과 요청에 대한 이벤트 핸들러 매서드를 등록할수 있는 객체를 생성한다: 성공적인 연산과 , 에러를 핸들링할 연산들(성공, 실패 콜백 함수를 지칭함).다음 코드는 XMLHttpRequest API가 어떻게 동작하는지를 보여준다:

```js

    var req = new XMLHttpRequest();
    req.open('GET', url);

    req.onload = function () {
        if (req.status == 200) {
                processData(req.response);
        } else {
            console.log('ERROR', req.statusText);
        }
    };

    req.onerror = function () {
        console.log('Network Error');
    };

    req.send(); // Add request to task queue

```

Note that the last line doesn’t actually perform the request, it adds it to the task queue. Therefore, you could also call that method right after open(), before setting up onload and onerror. Things would work the same, due to JavaScript’s run-to-completion semantics.

마지막 라인에서 실제로는 요청이 동작하지는 않는다, 이것은 task queue에 추가된다. 그러므로, 우리는 onload 와 onerror를 세팅하기 전에, `open()` 후에 메서드를 바로 호출 할 수 있다. 이것은 자바스크립트 run-to-completion semantics 덕택에 가능하다.


##### 24.3.1.1 Implicit requests  

The browser API IndexedDB has a slightly peculiar style of event handling:
browser IndexedDB API는 이벤트 핸들링에 대한 약간의 특이한 스타일을 가진다:

```js

    var openRequest = indexedDB.open('test', 1);

    openRequest.onsuccess = function (event) {
        console.log('Success!');
        var db = event.target.result;
    };

    openRequest.onerror = function (error) {
        console.log(error);
    };

```

You first create a request object, to which you add event listeners that are notified of results. However, you don’t need to explicitly queue the request, that is done by `open()`. It is executed after the current task is finished. That is why you can (and in fact must) register event handlers after calling `open()`.

처음으로 이벤트 리스너들 결과에 대한 통지를 받기 위해서 요청 객체를 생성한다. 그러나,  명시적으로 request 큐 할 필요가 없다, `open()` 의해서 완료되기 때문이다. 현재 Task 가 끝나게 된후에 이것은 동작한다. 이런 이유로 `open()` 호출 후에 이벤트 핸들러들을 사 사실상 등록해야한다.

If you are used to multi-threaded programming languages, this style of handling requests probably looks strange, as if it may be prone to race conditions. But, due to run to completion, things are always safe.

만약 당신이 멀티 쓰래딩 프로그래밍 언어를 사용한다면, 만약 레이스 컨디션이 일어날지도 모른다면,아마도 이러한 요청들에 대한 핸들링에 대한 스타일은 이상하게 보일지도 모른다. run to completion 덕택에 , 이러한 동작 항상 안전하다.

##### 24.3.1.2 Events don’t work well for single results(이벤트들은 하나의 결과들을 위해서 잘 동작하지 않는다)

This style of handling asynchronously computed results is OK if you receive results multiple times. If, however, there is only a single result then the verbosity becomes a problem. For that use case, callbacks have become popular.

만약 여러번이 결과를 받는다면 , 비동기적으로 연산되는 결과를 다루는 스타일이 좋다. 그러나, 만약, 오로지 장황하게 문제를 만들기 보다는 한개의 결과만 있다. 이러한 경우에는, callback이 더 일반적이다.(계속 결과를 받는 경우는 이벤트 리스너를 등록하는게 낫고, 한번 결과를 얻는 다면 callback 낫다는 이야기)

#### 24.3.2 Asynchronous results via callbacks(콜백을 통한 비동기적인 결과들)

If you handle asynchronous results via callbacks, you pass callback functions as trailing parameters to asynchronous function or method calls.

비동기적인 결과를 콜백을 통해서 핸들링 한다면, 당신은 비동기적인 함수 또는 메소드 호출에 대한 잡고있는 파라미터처럼 콜백 함수를 통과 시킨다.

The following is an example in Node.js. We read the contents of a text file via an asynchronous call to `fs.readFile()`:

다음 코드는 Node.js 에서의 예제이다. 우리는 `fs.readFile()`를 비동기적인 호출을 통하여 text 파일을 내용을 읽는다:

```js
    // Node.js
    fs.readFile('myfile.txt', { encoding: 'utf8' },
        function (error, text) { // (A)
            if (error) {
                // ...
            }
            console.log(text);
        });
```

If `readFile()` is successful, the callback in line A receives a result via the parameter text. If it isn’t, the callback gets an error (often an instance of Error or a sub-constructor) via its first parameter.

만약에 `readFile()`이 성공적이라면, A 라인의 콜백이 파라미터 text를 통해서 결과를 받환된다. 만약 아니라면, 첫번째 이 에러 콜백 함수의 첫번째 파라미터를 통해서 콜백은 에러를 얻는다.(가끔 에러객체나 그 에러객체의 상속 생성자)

The same code in classic functional programming style would look like this:

고전적인 함수형 프로그래밍 스타일의 코드는 이것과 같다:

```js
// Functional
readFileFunctional('myfile.txt', { encoding: 'utf8' },
    function (text) { // success
        console.log(text);
    },
    function (error) { // failure
        // ...
    });
```

#### 24.3.3 Continuation-passing style(지속적인-통과 스타일)

The programming style of using callbacks (especially in the functional manner shown previously) is also called continuation-passing style (CPS), because the next step (the continuation) is explicitly passed as a parameter. This gives an invoked function more control over what happens next and when.

callbacks 사용하는 프로그래밍 스타일(특히 이전에 함수형적인 방식에서 보건처럼) 을 CPS 스타일이라고 부른다, 왜냐하면 다음 단계(지속)를 명시적으로 파라미터로 통과시킨다. 이것은 어떤 것을 다음에나 언제 일어나게 할지 더 많은 통제를 invoked function에게 준다.

The following code illustrates CPS:
다음 코드는 CPS 를 표현하고 이싿.

```js
    console.log('A');
    identity('B', function step2(result2) {
        console.log(result2);
        identity('C', function step3(result3) {
           console.log(result3);
        });
        console.log('D');
    });
    console.log('E');

    // Output: A E B D C

    function identity(input, callback) {
        setTimeout(function () {
            callback(input);
        }, 0);
    }
```

For each step, the control flow of the program continues inside the callback. This leads to nested functions, which are sometimes referred to as callback hell. However, you can often avoid nesting, because JavaScript’s function declarations are hoisted (their definitions are evaluated at the beginning of their scope). That means that you can call ahead and invoke functions defined later in the program. The following code uses hoisting to flatten the previous example.

각각의 단계에서, 프로그램의 제어 흐름은 콜백안에서 지속된다. 이것은 중첩되는 함수를 이루는데, 이를 가끔 콜백 헬이라고 지칭한다.
그러나 종종 중첩되는 것을 피할수는 있는데, 왜냐하면 자바스크립의 함수 선언은 호이스팅되기 때문이다.( 함수 정의가 전역 스코프에 시작에서 평가된다). 프로그램에서 후에 정의된 함수들을 앞에서 호출하고 불러 올수있다.

```js
    console.log('A');
    identity('B', step2);
    function step2(result2) {
        // The program continues here
        console.log(result2);
        identity('C', step3);
        console.log('D');
    }
    function step3(result3) {
       console.log(result3);
    }
    console.log('E');
```

24.3.4 Composing code in CPS(CPS내부의 코드 조합)

In normal JavaScript style, you compose pieces of code via:
보통의 자바스크립트 스타일에서, 우리는 아래를 것들을 통해서 코드의 조각을 조합한다:

1.Putting them one after another. This is blindingly obvious, but it’s good to remind ourselves that concatenating code in normal style is sequential composition.(또 다른 후에 코드를 놓는것 ,이것은 명백하게 좋지는 않지만, 일반적인 스타일에서 연관된 코드를 연속적인 조합으로 하는것은 기억하기에는 좋다. 
2. Array methods such as `map()`, `filter() and forEach()` ( 배열의 `map()`, `filter() and forEach()` 메소드)
3. Loops such as `for` and `while`( `for` 과 `while` 같은 Loop들)

The library [Async.js](https://github.com/caolan/async) provides combinators to let you do similar things in CPS, with Node.js-style callbacks. It is used in the following example to load the contents of three files, whose names are stored in an Array. 

Async.js 라이브러리는 Node.js의 style의 콜백 같은 것을 CPS 방식으로 하는 것처럼 하도록 하는 combinators를 제공 해준다.

다음 예제에서 이름들이 배열로 저장된 3개의 파일의 내용을 로딩하기 위해서 사용되었다. 

```js

var async = require('async');

var fileNames = [ 'foo.txt', 'bar.txt', 'baz.txt' ];
async.map(fileNames,
    function (fileName, callback) {
        fs.readFile(fileName, { encoding: 'utf8' }, callback);
    },
    // Process the result
    function (error, textArray) {
        if (error) {
            console.log(error);
            return;
        }
        console.log('TEXTS:\n' + textArray.join('\n----\n'));
    });

```

#### 24.3.5 Pros and cons of callbacks( 콜백에 대한 찬성과 반대)

Using callbacks results in a radically different programming style, CPS. The main advantage of CPS is that its basic mechanisms are easy to understand. But there are also disadvantages:

콜백을 사용하는것은 CPS 라는 완전히 다른 프로그래밍 스타일을 일어나게 한다. CPS의 대한 주요 장점은 기본적인 메커니즘을 이해하는것은 쉽다. 하지만 이것은 또한 단점도 있다.

* Error handling becomes more complicated: There are now two ways in which errors are reported – via callbacks and via exceptions. You have to be careful to combine both properly.
* 에러 핸들링 이 매우 복잡해진다: 에러와 리포팅 되는것에대한 2가지 방법이 있다- 콜백을 통한것과 예외를 통한 방식으로

* Less elegant signatures: In synchronous functions, there is a clear separation of concerns between input (parameters) and output (function result). In asynchronous functions that use callbacks, these concerns are 
mixed: the function result doesn’t matter and some parameters are used for input, others for output.
* 다소 좋지 못한 시그니처들: 동기적인 함수에서는 입력(파라미터)과 반환(함수의 결과)사이의 명확한 관심사의 분리가 있다. 콜백을 사용한 비동기 함수에서는, 그러한 관심사가 합쳐진다. 함수의 결과는 중요하지 않고 몇몇 파라미터의 입력과 또다른 결과만 사용된다.

* Composition is more complicated: Because the concern “output” shows up in the parameters, it is more complicated to compose code via combinators.
* Composition 은 더 복잡하게 된다: “결과”에 대한 관심사가 파라미터에 있기 때문에, 이것은 combinators 통해서 더 조합되기 때문에 복잡해진다.

Callbacks in Node.js style have three disadvantages (compared to those in a functional style):
Node.js 스타일의 콜백은 3가지 단점을 가진다(함수형 스타엘 비교하여)

* The if statement for error handling adds verbosity.
* if 선언문이 장황하게 에러 처리를 위해서 추가된다. 
* Reusing error handlers is harder.
* 재귀되는 에러 핸들링이 매우 어렵다.
* Providing a default error handler is also harder. A default error handler is useful if you make a function call and don’t want to write your own handler. It could also be used by a function if a caller doesn’t specify a handler.
* 제공되는 기본 에러 핸들링도 또한 어렵다. 기본 에러 핸들링은 당신이 함수를 핸들러를 호출하게 하거나 , 핸들러를 작성하기 원치 않다면 유용하다. 하지만 또한 만약 측정 핸들러를 지정하기 않아도 함수로 사용될수 있다.
