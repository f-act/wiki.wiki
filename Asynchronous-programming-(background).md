- 출처
[Asynchronous programming (background)](http://exploringjs.com/es6/ch_async.html)


## 24. Asynchronous programming (background) 
This chapter explains foundations of asynchronous programming in JavaScript. It provides background knowledge for the next chapter on ES6 Promises.

### 24.1 The JavaScript call stack 
When a function f calls a function g, g needs to know where to return to (inside f) after it is done. This information is usually managed with a stack, the call stack. Let’s look at an example.

``
`function h(z) {`
    `// Print stack trace`
    `console.log(new Error().stack); // (A)`
`}`
`function g(y) {`
    `h(y + 1); // (B)`
`}`
`function f(x) {`
    `g(x + 1); // (C)`
`}`
`f(3); // (D)`
`return; // (E)`

``
Initially, when the program above is started, the call stack is empty. After the function call f(3) in line D, the stack has one entry:

Location in global scope
After the function call g(x + 1) in line C, the stack has two entries:

Location in f
Location in global scope
After the function call h(y + 1) in line B, the stack has three entries:

Location in g
Location in f
Location in global scope
The stack trace printed in line A shows you what the call stack looks like:

Error
    at h (stack_trace.js:2:17)
    at g (stack_trace.js:6:5)
    at f (stack_trace.js:9:5)
    at <global> (stack_trace.js:11:1)
Next, each of the functions terminates and each time the top entry is removed from the stack. After function f is done, we are back in global scope and the call stack is empty. In line E we return and the stack is empty, which means that the program terminates. JavaScript” by Axel Rauschmayer.