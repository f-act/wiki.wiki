출처
[Rxj란?](http://sculove.github.io/blog/2017/10/07/rxjsbook4/)

# Rxjs 

## 1.1 Rxjs와 Observable
   
   - RxJS는 Observable를 사용하여 비동기 및 이벤트 기반 프로그램을 작성하기 위한 라이브러리이다.

   - Rxjs는 옵저버 패턴을 적용한 Observable이라는 객체를 중식으로 동작하고 Observable은 다시 Observer에게 이벤트 또는 값을 전달한다. 
   
   - 이 때 모든 동작은 Observable안에서 여러개의 등록된 Observer의 **함수**를 호출하여 이벤트나 값을 전달하는 방식이다.