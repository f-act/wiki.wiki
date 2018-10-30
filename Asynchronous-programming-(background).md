- 출처
[Asynchronous programming (background)](http://exploringjs.com/es6/ch_async.html)


## 24. Asynchronous programming (background) 
This chapter explains foundations of asynchronous programming in JavaScript. It provides background knowledge for the next chapter on ES6 Promises.

### 24.1 The JavaScript call stack 
When a function f calls a function g, g needs to know where to return to (inside f) after it is done. This information is usually managed with a stack, the call stack. Let’s look at an example.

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