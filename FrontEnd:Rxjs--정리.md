출처
[Rxj란?](http://sculove.github.io/blog/2017/10/07/rxjsbook4/)

참고링크 (추가)
* 반응형 프로그래밍과 RxJS 이해하기 - https://hyunseob.github.io/2016/10/09/understanding-reactive-programming-and-rxjs/

# Why Rxjs? 

* 항상 어플리케이션의 상태 변화는 외부 입력에 의해서 변한다. 
  입력으로 들어오는 데이터, 이벤트 전달 방식이 비동기, 동기의 형태 들어온다.
  브라우져 환경상에 단일 스레드로 돌아가는 구조에서 비동기 형식으로 사용을 안하게 되면 성능 문제가 발생한다.
  하지만 비동기 방식으로 코드를 구현하면 callback 패턴이나 복잡한 구조가 되어서 오류나 버그라는 TradeOff가 발생한다.

* 하지만 Rxjs는 동기, 비동기 방식의 개발 방식을 시간의 관점이라는 추가하여, 하나의 일관된 형태로 유지할수 있도록 해준다. 

* Observable 이라는 하나의 객체를 통해서 모든 데이터/이벤트를 스트림이나 형태로 전달받아 비동기/동기적인 동작을 하나의 일관된 방식으로 처리할수 있도록 도와준다.

* 앱이라는 것은 추상적으로 보면 하나의 상태 머신이다. 항상 이벤트나 입력이 일어나면 매번 앱의 상태는 
  변경되고 이를 다른 컴포넌트에 전달해야한다. 하지만 Rxjs 방식은 이벤트를 발행하여 일반적으로 구독자가 받는 형식이기 때문에
  앱의 상태 자동 업데이트가 가능해지고 , 이벤트를 여러 컴포넌트에 전달도 가능하다.



## 1.1 Rxjs와 Observable
   
   - RxJS는 Observable를 사용하여 비동기 및 이벤트 기반 프로그램을 작성하기 위한 라이브러리이다.

   - Rxjs는 옵저버 패턴을 적용한 Observable이라는 객체를 중식으로 동작하고 Observable은 다시 Observer에게 이벤트 또는 값을 전달한다. 
   
   - 이 때 모든 동작은 Observable안에서 여러개의 등록된 Observer의 **함수**를 호출하여 이벤트나 값을 전달하는 방식이다.



## 1.2 Rxjs 개념들

* Observable
* Operator
* Observer
* Subscription
* Subject
* Scheduler

## 1.2 Rxjs 와 함수형 프로그래밍

- Rxjs가 함수형으로부터 얻은 지혜( lazy evaluation, immutable)




## 1.3 Operators

- [Scan 과 Reduce의 차이](https://stackblitz.com/edit/difference-between-reduce-scan?file=index.ts)