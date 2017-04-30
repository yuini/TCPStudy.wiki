# 1. 개요
OOP에서의 상속은 객체간 관계구축, 코드의 재활용 등의 이유로 사용되는 개념이다.

상위(부모)클래스의 메소드, 필드를 하위(자식)클래스가 받아서 사용할 수 있게 하는 기능이며, 오버로딩을 통해 재정의하여 사용할 수 도 있다. 다만, 생성자는 상속받지 않으며(사용은 가능하다. 하단 super항목 참조), 상위클래스에 정의된 접근지정자가 private일 경우, 하위클래스에서의 직접적인 접근은 불가능해진다.

Java는 다중상속을 지원하지 않으며, 단일상속만 지원한다. 다중상속에서 얻을 수 있는 이점은 인터페이스를 이용한다.

# 2. 사용
Java에서 상속에 사용되는 예약어는 `extends`이다.
```java
public class A {
 private int fieldA1 = 10;
 private int fieldA2 = 30;

 public A() {
  System.out.println("Class A");
 }

 public int getFieldA1(){
  return fieldA1;
 }

 public int getFieldA2(){
  return fieldA2;
 }
 
 public void methodOfA1(){
  System.out.println("Method A1");
 }

 public void methodOfA2(){
  System.out.println("Method A2");
 }
}
```
```java
public class B extends A {
 private int fieldA2 = 20;
 
 public B(){
  System.out.println("Class B");
 }

 public void methodOfA2(){
  System.out.println("Method A2 override in B");
 }

 public static void main(String[] args) {
  B classB = new B();
  System.out.println(classB.getFieldA1);
  System.out.println(classB.getFieldA2);
  classB.methodOfA1();
  classB.methodOfA2();
 }
}
```
<pre><code>
Class A
Class B
10
30
Method A1
Method A2 override in B
</pre></code>
클래스 변수의 접근지정자가 private일 경우, 하위클래스에서 동명의 변수를 선언하더라도, 다른 변수로 취급한다.

# 3. Object Class
Java의 모든 클래스는 Object 클래스를 암묵적으로 상속하고 있으며, Object에는 클래스의 기본적인 기능들이 정의되어 있다. 그 중, 자주 재정의되어 사용되는 메소드들로 `equals()` `hashCode()` `toString()` 이 있다.

## 3.1. boolean equals(Object obj)
메소드를 호출하는 객체와, 파라미터로 받은 객체의 value를 비교하여, 동일여부를 반환한다

`==`와의 차이점은, `==`는 객체의 주소값을 비교하여 판단하고, equals는 value를 비교한다는 점이다.

```java
public class A {
 public static void main(String[] args) {
  Integer A = new Integer(10);
  Integer B = new Integer(10);
  System.out.println(A.equals(B));
  System.out.println(A==B);
 }
}
```
<pre><code>
true
false
</pre></code>
A와 B는 각각 10의 Integer 객체이다. equals는 값을 비교하기 때문에 true를 반환, ==는 주소값을 비교하기 때문에 false를 반환하는 점을 볼 수 있다.
## 3.2. int hashCode()
호출한 객체의 hashcode를 반환하는 메소드이다.
## 3.3. String toString()