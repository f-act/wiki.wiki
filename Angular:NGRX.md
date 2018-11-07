[@ngrx/store](https://github.com/ngrx/platform/blob/master/docs/store/README.md)


@ngrx/store 
- Redux에서 영감을 받은 앵귤러 어플리케이션을 위한 Rxjs 기반 상태관리 

- @ngrx/store 는 앵귤러 최상의 어플리케이션의 일관되고, 성능기준에 부합하게 작성되게 도울수 있도록 설계된 통제된 상태 컨테이너이다.

핵심 사상들:
* 상태는 하나이고, 데이터 구조는 불변적이다.
* 액션을 상태를 변화를 기술한다.
* reducers라고 불리우는 순수 함수들은 이전의 상태를 가지고 다음 액션의 연산한 새로운 상태를 가져온다.
* State는 Store, 상태에 대한 observable , 액션에 대한 observer들에 접근된다.

이러한 핵심 원칙은 어플리케이션 도처에서 변화 감지에 대한 지능적이고, 성능기준에 부합되게 하는 OnPush change detection 전략을 사용할수 있게 하는 만들어진 컴포넌트들이 되게 한다.



[ngrx-introduce](https://gist.github.com/btroncone/a6e4347326749f938510)