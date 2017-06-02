# 1. 개요

Program, Process, Thread의 차이

* Program - 명령어의 집합
* Process - 메모리 상에 올라간 프로그램의 단위
* Thread - Process내부에서 흘러가는 작업의 단위

Thread를 이용함으로써, 작업을 병렬적으로 처리할 수 있게 된다.

# 2. 사용
Java에서는 `Thread`Class를 상속, `run`Method를 오버라이드한 뒤, `start`Method를 호출하여 Thread를 생성한다.
```java
public class ThreadTest extends Thread {
 private int id;
 
 public ThreadTest(int id){
  this.id = id;
 }

 public void run(){
  System.out.println("Thread Number" + id + "Start");
  System.out.println("Thread Number" + id + "End");
 }

 public static void main(String[] args){
  System.out.println("Main Start");

  for(int i=0; i<10; i++){
   ThreadTest test = new ThreadTest(i);
   test.start();
  }

  System.out.println("Main End");
 }
}
```

```
Main Start
```