Map은 인터페이스 / key,value의 쌍으로 이루어진 데이터의 집합
인터페이스를 구현하기 위해서는 구현 클래스가 필요하다.
Map의 구현 클래스로는 HashTable, HashMap, SortedMap 등이 있다

Map 사용하기

Interface Map <Object, Object>


***
Map 안에 값 넣기 // Map.Put(key, value);

Map 안에 값 가져오기 // Map.get(key);

Map 크기 확인 // Map.size();

Map 안의 내용 변경하기 // Map.replace(key,value);

Map 안에 특정 Key, Value 들었는지 확인 // Map.containsKey(key); Map.containValue(value);

Map 안에 내용 삭제 // Map.remove(key);


Class HashMap<Object, object>

예시1)

![aaaa](https://user-images.githubusercontent.com/117071413/211224631-b74384a2-b0c3-4d5e-9e6b-ef4d82ff4b93.png)

예시2)

![bbbb](https://user-images.githubusercontent.com/117071413/211224753-10c3658c-5bab-4afc-b7b7-59f00a970861.png)


