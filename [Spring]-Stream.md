Stream은 배열 또는 컬렉션 인스턴스에 함수 여러 개를 조합해서 원하는 결과를 필터링하여
가공된 결과를 얻는 기술 // 배열과 컬렉션을 함수형으로 처리할 수 있음

간단하게 병렬처리가 가능함. 하나의 작업을 둘 이상의 작업으로 진행.
쓰레드를 이용해 많은 요소들을 빠르게 처리할 수 있음

Stream의 내용을 3가지로 요약하면 다음과 같다.
1. 생성하기 : 스트림 인스턴스 생성
2. 가공하기 : 필터링, 맵핑 등 원하는 결과를 만들어가는 중간 작업
3. 결과 만들기: 최종적으로 결과를 만들어내는 작업

배열 스트림 / 컬렉션 스트림을 사용한 방법

배열 스트림

![aaaa](https://user-images.githubusercontent.com/117071413/211224909-07868d80-4eca-434b-99d8-c82d2bad6c5d.png)

컬렉션 타입( Collection, List, Set) 인터페이스에 추가된 디폴트 메소드를 이용한 스트림

![aaaa](https://user-images.githubusercontent.com/117071413/211224942-0fc930a0-dc0a-47e0-bc28-abb239953378.png)

결과)

![aaaa](https://user-images.githubusercontent.com/117071413/211225006-4c215fd0-5062-476d-b440-15df5958d20c.png)

기본 타입형 스트림

![aaaa](https://user-images.githubusercontent.com/117071413/211225029-d4fdffe1-60d6-4013-918a-0979ec45793f.png)

문자열 스트림

![Cap 2023-01-09 08-51-38-561](https://user-images.githubusercontent.com/117071413/211225198-ad4f4ae1-c762-4cfd-b880-84aa187617c5.png)
