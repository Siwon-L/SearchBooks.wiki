## 구현해야할 기능
즐겨찾기한 책의 `Isbn`을 담고있는 `FavoritesBookStorage`에서 `Isbn` 배열을 가져와 해당 배열을 통해 `endPoint` 배열로 변환하여 여러번의 네트워크 통신을 하여 통신을 통해 받은 `Book`을 `books` 배열에 담아 반환하는 기능

## 코드
![](https://i.imgur.com/FxR75Fg.png)

## 문제상황
![](https://i.imgur.com/9oYKv9P.gif)

Test를 위해 Storage에 3개의 `Isbn`을 미리 저장해 두었지만, 결과는 원하는 결과가 나오지 않았다. 

위와 같은 문제가 발생한 이유는 `books`라는 공유 자원에 여러 스레드가 접근하면서, Race Condition이 발생

Race Condition을 해결하기 위해선 DispatchSemaphore, Custom Serial Queue, NSLock, Dispatch Barrier등이 있지만(자세한 내용은 [Race Condition과 Thread Safe](https://siwon-code.tistory.com/34)), 가장 간단한 NSLock을 이용하여 문제를 해결해보았다.

- 수정된 코드


![](https://i.imgur.com/L6ueRqS.png)
- 결과

![](https://i.imgur.com/QCPmFpe.gif)

원하는 결과를 얻어낼 수 있었다. 

하지만, 이번에 블로그를 보다 Swift Concurrency에서 `withTaskGroup`을 이용하면, 따로 Race Condition 처리를 하지 않아도 Thread Safe하게 코드를 동작 시킬 수 있다는 글을 읽은것 같아 찾아보고 적용해보았다.

- 2차 수정 코드


![](https://i.imgur.com/8HOb7wQ.png)
- 결과


![](https://i.imgur.com/N4nHmQQ.gif)

따로 Race Condition 처리 없이 원하는 결과를 얻을 수 있었다. 그래도 깔끔해 보이는 코드는 Rx를 이용한 코드인 것 같다.
하지만, Swift Concurrency 따끈한 신기술이고, 다양한 [장점](https://siwon-code.tistory.com/36)도 많으니 위 코드로 확정!