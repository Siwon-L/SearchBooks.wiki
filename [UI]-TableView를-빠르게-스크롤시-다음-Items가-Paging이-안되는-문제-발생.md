## 구현해야할 기능

성능을 위해서 사용자가 일정 스크롤을 내렸을 시 다음 검색 결과를 가져오는 Paging 기능

## 코드

![](https://i.imgur.com/stBbOOV.png)

UITableView의 didScroll을 이용하여, 계속적으로 사용자가 스크롤 한 수치를 계산해 스크롤이 일정량을 넘어가면, `loadNextPage` Action이 실행되는 기능

## 문제상황

![](https://i.imgur.com/KzutftB.gif)

위 gif와 같이 일정 스크롤이 내려가면, 순차적으로 20개씩 검색 결과를 가져오는 것이 아닌 한 번에 여러 개의 요청을 보낸다.

좀 더 눈으로 확인하기 쉽게 로그를 찍어보았다.

![](https://i.imgur.com/JwDzYZd.gif)

위와 같이 약 6번의 네트워크 요청이 한 번에 발생한다.

위와 같은 문제는 didScroll은 스크롤이 움직일 때마다 호출되기 때문에 스크롤을 빠르게 내렸거나 혹은, 다음 검색 결과가 로드되어도, 기준점을 넘지 못해 한 번에 여러 개의 요청이 발생되어다.

이와 같은 문제를 막기 위해 

![](https://i.imgur.com/2QDv5So.png)

`.distinctUntilChanged()` 오퍼레이터를 추가

![](https://i.imgur.com/1eaFgaB.gif)

하지만, 위와 같이 빠르게 스크롤 시 다음 검색 결과가 로드되지 않았다.

때문에,

![](https://i.imgur.com/sfE1seE.png)

didScroll 대신 prefetchRow를 그리고,

![](https://i.imgur.com/XDlINap.png)

기존처럼 VC에서 계산하는 게 아닌 Reactor에서 계산하도록 수정하였다. 추가로 요청이 겹치는 것을 대비해 `case setLoading(Bool)`라는 Mutation과 `isLoding`이라는 State를 추가하여 이를 방지하였다.