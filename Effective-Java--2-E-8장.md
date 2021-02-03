# 일반적인 프로그래밍 원칙들

***
## 1. 지역변수의 유효범위를 최소화 하라
* 자바에서 명령문(statement)을 둘 수 있는 자리에는 변수도 선언 가능
* 지역 변수의 유효범위를 최소화 하기 위해 처음 사용하는 곳에 선언
* 거의 모든 지역 변수 선언에는 초기값(initializer)이 포함
* while문 보다는 for문 사용

ex01) 컬렉션 순환 시 예제
```java
// 컬렉션을 순회할 때는 이 숙어대로 하는 것이 바람직
for (Element e : c) {
    foSomething(e;
}
```
<br>

ex02) while문 사용 시 발견되는 버그
```java
Iterator<Element> i = c.iterator();
while (i.hasNext()) {
    doSomething(i.next());
}
...

Iterator<Element> i2 = c2.iterator();
while (i.hasNext()) {                 // 버그!
    doSomethingElse(i2.next());
}
```
> - copy and paste하여 코드 작성 시 위와같은 버그 발견<br>
> - 새로운 순환문에서 변수 i2를 초기화 하였으나, 실제로는 전 순환문의 변수 i를 사용<br>
> - i가 유효범위 안에 있기 때문에 컴파일 및 실행이 되지만 의도와 맞지 않게 동작함
<br>

ex03) for문을 사용한 예제
```java
for (Iterator<Element> i = c.iterator(); i.hasNext(); } {
    soSomething(i.next());
}
...

// 심볼 i를 찾을 수 없다면서 컴파일 시점에 오류 발생
for (Iterator<Element> i2 = c2.iterator(); i.hasNext(); } {
    doSomething(i2.next());
}
```
> - 선언한 변수명이 다를 시 컴파일 오류 발생
> - 각각의 for문은 서로 의존성이 없으므로 같은 변수명을 거듭 사용 가능
> - while문 보다 코드 길이가 짧아서 가독성 높음
<br>

ex04) 순환문 내에 두 개의 변수를 선언하는 예제
```java
for (int i = 0; n = expensiveComputation(); i < n; i++ ) {
    doSomthing(i);
}
```
> - 변수 i와 n의 유효범위는 for문 안으로 제한됨
> - n의 값을 미리 계산해 넣어두고 사용함으로써 매번 재계산 할 필요가 
* 메서드의 크기를 줄이고 특정한 기능에 집중
<br>

## 2. for문 보다는 for-each문을 사용하라
* for-each문은 전통적인 for문에 비해 명료하고 버그 발생 가능성도 적으며, 성능도 for문에 뒤지지 않음

ex05) 컬렉션이나 배열 순회 시 예제
```java
// 컬렉션이나 배열 순회할 때는 이 숙어를 따르자
for (Element e : elements) {
    doSomthing(e);
}
```
> - for-each문에서 ‘:’ 기호는 “안에있는(in)" 의 의미
> - 해석 : elements 안에 있는 e 각각에 대해서 순회
<br>

ex06) 두 개의 컬렉션에 대한 순환문을 중첩시킬 때 발생하는 버그
```java
enum Suit { CLUB, DIAMOND, HEART, SPADE }
enum Rank { ACE, DEUCE, THREE, FOUR, FIVE, SIX, SEVEN, EIGHT,
    NINE, TEN, JACK, QUEEN, KING }
...
Collection<Suit> suits = Arrays.asList(Suit.values());
Collection<Rank> ranks = Arrays.asList(Rank.values());

List<Card> deck = new ArrayList<Card>();
for (Iterator<Suit> i = suits.iterator(); i.hasNext(); )
    for (Iterator<Rank> j = ranks.iterator(); j.hasNext(); )
deck.add(new Card(i.next, j.next()));
```
> - 바깥족 순환문 안에서 카드 종류별로 4회 호출되어야 하는데, 안쪽 순환문에서 호출되어 카드 숫자별로 13회 호출됨
> - NoSuchElementException 발생
<br>

ex07) 두 개의 컬렉션에 대한 순환문을 중첩시킬 때 발생하는 버그2
```java
// 주사위를 두 번 굴렸을 때 얻을 수 있는 모든 조합 출력
enum Face { ONE, TWO, THREE, FOUR, FIVE, SIX }
...
Collection<Face> faces = Arrays.asList(Face.values());

for (Iterator<Face> i = faces.iterator(); i.hasNext(); )
    for (Iterator<Face> j = faces.iterator(); j.hasNext(); )
System.out.println(i.next() + " " + j.next());
```
> - 위 프로그램은 예외를 발생하지 않으나 짝패만 출력하게 됨(“ONE ONE”부터 “SIX SIX”)
<br>

ex08) ex06)을 해결하기 위한 방법
```java
for (Iterator<Suit> i = suits.iterator(); i.hasNext(); ) {
    Suit suit = i.next();
    for (Iterator<Rank> j = ranks.iterator(); j.hasNext(); )
deck.add(new Card(suit, j.next()));
}
```
> - 바깥쪽 순환문의 유효범위 안에 새로운 변수 추가
<br>

ex09) for-each문을 중첩하여 간결하게 코딩한 예제
```java
for (Suit suit : suits)
    for (Rank rank : ranks)
deck.add(new Card(suit, rank));
```
<br>

* for-each문으로 컬렉션과 배열뿐 아니라 Iterable 인터페이스를 구현하는 어떤 객체도 순회할 수 있음

ex10) Iterable 인터페이스
```java
public interface Iterable<E> {
    // 이 Iterable 안에 있는 원소들에 대한 반복자 반환
    Iterator<E> iterator();
}
```
> - 원소들의 그룹을 나타내는 자료를 작성할 때는 Iterable을 구현하여 클라이언트가 for-each문을 통해 해당 자료형을 순회할 수 있도록 함 
<br>

* for-each문 미적용 사항
> **① 필터링(filtering)**
  <br>컬렉션을 순회하다가 특정한 원소를 삭제할 필요가 있다면, 반복자의 remove 메서드를 호출해야 하기 위해 반복자를 명시적으로 사용. <br>
> **② 변환(transforming)**
  <br>리스트나 배열을 순회하다가 그 원소 가운데 일부 또는 전부의 값을 변경해야 한다면, 원소의 값을 수정하기 위해 리스트 반복자나 배열 첨자가 필요.<br>
> **③ 병렬순회(parallel iteration)**
  <br>여러 컬렉션을 병렬적으로 순회해야 하고, 모든 반복자나 첨자 변수가 발맞춰 나아가도록 구현해야 한다면 반복자나 첨자변수를 명시적으로 제어
<br>

## 3. 정확한 답이 필요하다면 float와 double은 피하라
* float와 double은 특히 돈과 관계된 계산에는 적합하지 않음

ex11) 잘못된 돈계산 프로그램
```java
//금전 계산에 부동 소수점 연산을 사용하는 잘못된 프로그램
public static void main(String[] args) {
    double funds = 1.00;
    int itemsBought = 0;
    for (double price = .10; funds >= price; price += .10) {
        funds -= price;
        itemsBougth++;
    }
    System.out.println(itemBougth + " items bought.");
    System.out.println(“Change: $" + funds);
}
```
> - 1달러를 가지고 있고 10센트, 20센트, 30센트 등의 가격이 붙은 사탕을 구매하려 할 때 가장 싼 사탕부터 시작해 차례대로 비싼 사탕을 구매시 몇 개의 사탕을 구매하고, 잔돈이 얼마인지 계산하는 예제
<br>

* 돈 계산을 할 때는 BigDecimal, int 또는 long을 사용
          
ex12) ex11) 예제를 double 대신 BigDecimal로 변경
```java
public static void main(String[] args) {
    final BigDecimal TEN_CENTS = new BigDecimal(".10");

    int itemsBought = 0;
    BigDecimal funds = new BigDecimal("1.00");
    for (BigDecimal price = TEN_CENTS;
            funds.compareTo(price) >= 0;
            price = price.add(TEN_CENTS)) {
        funds = funds.subtract(price);
        itemsBought++;
    }
    System.out.println(itemsBought + " items bought.");
    System.out.println("Change: $" + funds);
}
```
<br>

* 성능이 중요하고 소수점 아래 수를 직접 관리해도 상관없으며 계산할 수가 심하게 크지 않을 때는 int나 long 사용

ex13) 달러단위에서 센트 단위로 계산하기(int 형 사용)
```java
public static void main(String[] args) {
    int itemsBought = 0;
    int funds = 100;
    for (int price = 10; funds >= price; price += 10) {
        funds -= price;
        itemsBought++;
    }
    System.out.println(itemsBought + " items bought.");
    System.out.println("Money left over: " + funds + " cents");
}
```
<br>

* 관계된 수치
> ① 십진수 아홉 개 이하로 표현이 기능할 때는 int 사용
> <br>② 18개 이하로 표현 가능할 때는 long 사용
> <br>③ 그 이상일 때는 BigDecimal 사용
<br>

## 4. 객체화된 기본 자료형 대신 기본 자료형을 이용하라
* 기본 자료형과 객체화된 기본 자료형 사이의 차이점
> ① 기본 지료형은 값만 가지지만 객체화된 기본 자료형은 값 외에도 신원(identity)을 가짐
> <br>② 기본 자료형에 저장되는 값은 전부 기능적으로 완전한 값(fully functional value)이지만, 객체화된 기본 자료형에 저장되는 값에는 그 이외에도 이무 기능도 없는 값, 즉 null 존재
> <br>③ 기본 자료형은 시간이나 공간 요구량 측면에서 일반적으로 객체 표현형보다 효율적

* 객체화된 기본 자료형에 == 연산자를 사용하는 것은 오류

ex14) 비교자(comparator) 오류 예제
```java
Comparator<Integer> naturalOrder = new Comparator<Integer>() {
    public int compare(Integer first, Integer second) {
        return first < second ? -1 : (first == second ? 0 : 1);
    }
};
```
> * naturalOrder.compare(new Integer(42), new Integer(42))의 값을 찍어보면 1을 반환함
> * ==는 false를 반환하였으므로 잘못된 값이라는 것을 알 수 있음
<br>

ex15) 비교자(comparator) 오류 해결 예제
```java
Comparator<Integer> naturalOrder = new Comparator<Integer>() {
    public int compare(Integer first, Integer second) {
        int f = first; // Auto-unboxing
        int s = second; // Auto-unboxing
        return f < s ? -1 : (f == s ? 0 : 1); // No unboxing
    }
};
```
> * first와 second의 실제 값을 담을 두 개의 지역 int변수를 추가하여, 이 두 변수를 이용해 값을 비교
<br>

* 객체화된 기본 자료형과 기본 자료형을 한 표현식 안에 뒤섞으면 비객체화가 자동으로 일어나며, 그 과정에서 NullPointerException이 발생
        
ex16) 객체화된 기본자료형 비교시 오류
```java
public class Unbelievable {
    static Integer i;

    public static void main(String[] args) {
        if (i == 42)
            System.out.println("Unbelievable");
    }
}
```
> * Integer 객체 i와 int값 42가 비교되기 때문에 (i == 42)를 계산할 때 NullPointException 발생
> * Integer를 int로 고쳐주면 문제 해결 가능
<br>

* 기본 자료형 값을 객체화하는 과정에서 불필요한 객체들이 만들어지면 프로그램 성능이 저하됨
          
ex17) 객체화된 기본자료형 성능이슈 예제
```java
// 무시무시할 정도로 느린 프로그램. 어디서 객체가 생성되는지 알겠는가?
public static void main(String[] args) {
    Long sum = 0L;
    for (long i = 0; i < Integer.MAX_VALUE; i++) {
        sum += i;
    }
    System.out.println(sum);
}
```
> * 지역변수 sum을 long이 아닌 Long으로 선언
> * 오류나 경고없이 컴파일 되지만 변수가 계속 객체화와 비객체화를 반복하기 때문에 성능이 느려짐
<br>

## 5. 다른 자료형이 적절하다면 문자열 사용은 피하라
* 문자열은 값 자료형(value type), enum자료형, 혼합 자료형(aggregate type)을 대신하기엔 부족

ex18) 문자열을 혼합 자료형으로 쓴 부적절한 예제
```java
String compoundKey = className + "#" + i.next();
```
> - 필드 구분자로 사용한 문자가 필드 안에 들어가버리면 문제 발생
> - 각 필드를 사용시 문자열 파싱에 성능이 느리고 오류 발생 가능성 높음
> - equals, toString, compareTo 메서드 제공 불가
> - String이 제공하는 기능만 사용 가능
<br>

* 문자열은 권한(capability)을 표현하기에 부족

ex19) 문자열을 권한으로 사용하는 부적절한 예제
```java
// 문자열을 권한으로 사용하는, 잘못된 예제
public class ThreadLocal {
    private ThreadLocal() { } // 객체를 만들 수 없다

    // 주어진 이름이 가리키는 스레드 지역 변수와 값 설정.
    public static void set(String key, Object value);

    // 주어진 이름이 가리키는 스레드 지역 변수의 값 반환.
    public static Object get(String key);
}
```
> - 문자열이 스레드 지역 변수의 전역적인 이름공간임
> - 다른 클라이언트와 같은 지역 변수명을 사용한다면 동일한 변수를 공유하게 되어 오류 발생
<br>

ex20) 문자열을 위조 불가능(unforgeable) 키로 변경
```java
public class ThreadLocal {
    private ThreadLocal() { } // 객체를 만들 수 없다

    public static class Key { // (권한)
        Key() { }
    }

    // 유일성이 보장되는, 위조 불가능 키를 생성
    public static Key getKey() {
        return new Key();
    }

    public static void set(Key key, Object value);
    public static Object get(Key key);
}
```
<br>

ex21) 정적 메서드 -> 키의 객체 메서드
```java
public final class ThreadLocal {
    public ThreadLocal();
    public void set(Object value);
    public Object get();
}
```
> - 정적메서드들은 사실 더 이상 필요 없음
> - 키의 객체 메서드(instance method)로 생성
> - 키는 더 이상 스레드 지역변수가 아닌 자체가 스레드 지역 변수가 됨
<br>

ex22) 형 안전성을 보장하기 위해 제네릭으로 선언
```java
public final class ThreadLocal<T> {
    public ThreadLocal();
    public void set(T value);
    public T get();
}
```
<br>

## 6. 문자열 연결 시 성능에 주의하라
* n개의 문자열에 연결 연산자를 반복 적용해서 연결하는 데 드는 시간은, n^2에 비례
          
ex23) 청구서 예제 - 문자열을 연결하는 잘못된 방법
```java
// 문자열을 연결하는 잘못된 방법 - 성능이 엉망이다
public String statement() {
    String result = "";
    for (int i = 0; i < numItems(); i++)
        result += lineForItem(i); // String concatenation
    return result;
}
```
> - 항목 숫자 제곱에 비례하는 성능을 냄
<br>

* 만족스런 성능을 얻으려면 String 대신 StringBuilder를 써서 청구서를 저장
          
ex24) 청구서 예제 - StringBuilder 사용
```java
public String statement() {
    StringBuilder b = new StringBuilder(numITems() * LINE_WIDTH);
    for (int i = 0; i < numItems(); i++)
        b.append(lineForItem(i));
    return b.toString();
}
```
> - append 메서드를 사용하면 항목 숫자에 비례하는 성능을 냄
<br>

## 7. 객체를 참조할 때는 그 인터페이스를 사용하라
* 객체를 참조할 때 만일 적당한 인터페이스 자료형이 있다면 인자나 반환값, 변수, 그리고 필드의 자료형은 클래스 대신 인터페이스로 선언
         
ex25) 인터페이스를 자료형으로 사용하고 있는 올바를 예제
```java
List<Subscriber> subscribers = new Vector<Subscriber>();
```
<br>

ex26) 클래스를 자료형으로 사용하는 부적절한 예제
```java
Vector<Subscriber> subscribers = new Vector<Subscriber>();
```
<br>

* 인터페이스를 자료형으로 쓰는 습관을 들이면 프로그램은 더욱 유연해짐
* 인터페이스가 없는 경우에는 필요한 기능을 제공하는 클래스 가운데 가장 일반적인 클래스를 클래스 계층 안에서 찾아서 이용
<br>

## 8. 리플렉션 대신 인터페이스를 이용하라
* java.lang.reflect의 핵심 리플렉션 기능(core reflection facility)을 이용하면 메모리에 적재된 클래스의 정보를 가져오는 프로그램을 작성할 수 있음
> - 리플렉션 단점
>> - 컴파일 시점에 자료형을 검사하여 얻을 수 있는 이점들 포기
>> - 코드 가독성 떨어짐
>> - 성능이 낮음
* 일반적인 프로그램은 프로그램 실행 중에 리플렉션을 통해 객체를 이용하려 하면 안됨
* 객체 생성은 리플렉션으로 하고 객체 참조는 인터페이스나 상위 클래스를 통함

ex27) 리플렉션 객체생성, 인터페이스 참조 예제
```java
// 객체 생성은 리플렉션으로, 참조와 사용은 인터페이스로
public static void main(String[] args) {
    // 클래스 이름을 Class 객체로 변환
    Class<?> cl = null;
    try {
        cl = Class.forName(args[0]);
    } catch(ClassNotFoundException e) {
        System.err.println("Class not found.");
        system.exit(1);
    }

    // 해당 클래스의 객체 생성
    Set<String> s = null;
    try {
        s = (Set<String>) cl.newInstance();
    } catch(IllegalAccessException e) {
        System.err.println("Class not accessible.");
        System.exit(1);
    } catch(InstantiationException e) {
        System.err.println("Class not instantiable.");
        System.exit(1);
    }

    // 집합 이용
    s.addAll(Arrays.asList(args).subList(1, args.length));
    System.out.println(s);
}
```

## 9. 신중하게 최적화하라
* 구조적인 원칙(architectural principle) 준수
> - 정보은닉 원칙을 지키며 시스템의 다른 부분에는 영향을 주지 않으며 독립적으로 변경할 수 있도록 설계
* API를 설계할 때 내리는 결정들이 성능에 어떤 영향을 끼칠지 고민 필요
> - 좋은 성능을 내기 위해 API를 급진적으로 바꾸는 것은 바람직하지 않음
* 최적화를 시도할 때마다, 전후 성능을 측정하고 비교
> - 시스템 구현 후 성능을 측정하여 충분히 빠르다면 끝, 그렇지 않다면 프로파일링 도구의 도움을 받아서 문제가 되는 것을 알아낸 다음 최적화
> - 가장 먼저 확인할 점은 알고리즘