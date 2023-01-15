제대로 된 스펙을 사용하려면 java 16이상의 버전을 사용해야함 -> 아직 한국의 자바 환경은 8버전이 주를 이루고 있음

불변(immutable)
  - 파라미터, 리턴 타입으로 호출

```Java

public record sample (String x, String y) { }

```

* x, y 변수가 private final 필드로 선언
* public으로 읽기 접근 메소드가 같은 이름과 타입으로 만들어짐 ( public String x() , public String y() )
* x, y 를 초기화하는 public 생성자도 만들어진다
* equals, hashCode의 구현이 가능해진다
* toString 메소드의 구현도 가능해진다
