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
호출한 객체의 hash값을 반환하는 메소드이다.
```java
public class A {
 public static void main(String[] args) {
  Integer A = new Integer(10);
  Integer B = new Integer(10);
  System.out.println(A.hashCode());
  System.out.println(B.hashCode());
 }
}
```
<pre><code>
64578
64578
</pre></code>

### 3.2.1. Arrays.hashCode()
Arrays클래스의 hashCode메소드는 이렇다.
```java
public class Arrays {
 public static int hashCode(Object a[]) {
  if(a == null)
   return 0;
  int result = 1;
  for(Object element : a)
   result = 31 * result + (element == null ? 0 : element.hashCode());
  return result;
 }
}
```
타 기본 클래스 (String, Integer ... ) 의 hashCode() 메소드도 위와 비슷하게 구성되어 있다.
눈여겨 볼 부분은 hash값 연산에 곱해지는 상수 31, 재정의되지 않은 대부분의 hashCode() 연산에는 상수 31이 사용되고 있다.

### 3.2.2. 31
31이 소수이기 때문에 사용한다. 

조금 더 자세히 설명하면, 짝수를 택했을 경우, 곱셈의 결과가 오버플로우 된다면 이 값이 유실되기 때문이다. 2^n을 곱하는것은 비트의 이동을 의미하기 때문이다. 31이라는 값에 어떤 특별한 이유가 있지는 않지만 (2^n-1 이 되는 소수중 적절하다 생각한 값이 아닐까 싶다) 관례적으로 사용한다. 31을 사용함으로써 얻는 이점은, 비트이동과 뺄셈으로 곱셈을 대체할 수 있다는 것이다.

`reference. Effective Java (Joshua Bloch)`

### 3.2.3. 규약
hashCode() 메소드를 override할때 유의해야 할 사항
```
1. equals()로 비교한 두 객체가 같다면(return true), hashCode()도 같은 값을 반환한다.
2. hashCode()의 값이 같다고 equals()의 값이 항상 같지는 않다.
3. equals()로 비교한 두 객체가 달라도(return false), hashCode()값도 다르진 않다.
   하지만, 성능을 위해서는 다른 값이 출력되는 것이 좋다.
```
## 3.3. String toString()
클래스의 내용을 문자열(String)으로 반환해준다.

```java
public class Object {
 public String toString() {
  return getClass().getName() + "@" + Integer.toHexString(hashCode());
 }
}
```
위 코드는 Object 클래스의 toString() 메소드이다. 보는바와 같이, override 되지않은 toString은 단순히 클래스의 이름과, hashcode값만을 반환한다. 따라서, 구현하는 클래스의 성격에 잘 맞도록 override해 주어야 한다.

String 클래스의 toString()
```java
public class String {
 public String toString() {
  return this
 }
}
```
이런식으로

```java
public class A {
 public static void main(String[] args) {
  Object A = new Object();
  Integer B = new Integer(3);
  String C = new String("ABC);
  
  System.out.println(A.toString());
  System.out.println(B.toString());
  System.out.println(C.toString());
 }
}
```
<pre><code>
java.lang.Object@659e0bfd
3
ABC
</pre></code>