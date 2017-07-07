# 1. 개요

Program, Process, Thread의 차이

* Program - 명령어의 집합
* Process - 메모리 상에 올라간 프로그램의 단위
* Thread - Process내부에서 흘러가는 작업의 단위

Thread를 이용함으로써, 작업을 병렬적으로 처리할 수 있게 된다.

# 2. 사용

## 2.1. 클래스
`Thread`Class를 상속, `run`Method를 Override한 뒤, `start`Method를 호출하여 Thread를 생성한다.
```java
public class ThreadTest extends Thread {
	private int id;
	
	public ThreadTest(int id){
		this.id = id;
	}
	
	@Override
	public void run() {
		// TODO Auto-generated method stub
		System.out.println("Thread Number" + id + "Start");
		System.out.println("Thread Number" + id + "End");
	}
	
	
	public static void main(String[] args) {
		
		System.out.println("Main Start");
		
		for(int i=0; i<10;i++){
			ThreadTest test = new ThreadTest(i);
			test.start();
		}
		
		System.out.println("Main End");
	}

}
```

```
Main Start
Thread Number2Start
Thread Number1Start
Thread Number1End
Thread Number0Start
Thread Number3Start
Thread Number2End
Thread Number4Start
Thread Number4End
Thread Number3End
Main End
Thread Number5Start
Thread Number0End
Thread Number6Start
Thread Number6End
Thread Number5End
Thread Number7Start
Thread Number9Start
Thread Number8Start
Thread Number9End
Thread Number7End
Thread Number8End
```

## 2.2. 인터페이스
`Thread` Method를 상속해서 구현을 하면, 다른 메소드를 상속할 수 없게 된다는 약점이 있다. 그런 약점을 위해, `Runnable` Interface가 존재한다. 사용법은 동일. `Runnable` Interface를 구현, `run` Method를 Override한다.

```java
public class ThreadTest implements Runnable {

	private int id;
	
	public ThreadTest(int id){
		this.id = id;
	}
	
	@Override
	public void run() {
		// TODO Auto-generated method stub
		System.out.println("Thread Number" + id + "Start");
		System.out.println("Thread Number" + id + "End");
	}
	
	public static void main(String[] args) {
		System.out.println("Main Start");
		
		for(int i=0; i<10; i++){
			ThreadTest test = new ThreadTest(i);
			Thread tr = new Thread(test);
			tr.start();
		}
		
		System.out.println("Main End");
	}
	
}
```

```
Main Start
Thread Number0Start
Thread Number1Start
Thread Number2Start
Thread Number0End
Thread Number3Start
Thread Number2End
Thread Number1End
Thread Number3End
Thread Number4Start
Thread Number4End
Thread Number5Start
Thread Number5End
Thread Number7Start
Thread Number6Start
Main End
Thread Number7End
Thread Number8Start
Thread Number6End
Thread Number8End
Thread Number9Start
Thread Number9End
```

# 3. Thread & Runnable
`Thread`Class, `Runnable`Interface 둘 다 `run`Method를 Override 해서 thread를 생성하는데 사용한다는 공통점이 있다. 하지만 약간의 차이점이 있는데, `Thread`를 상속한 클래스는 `start`Method를 호출해서 thread를 생성하지만, `Runnable`Interface를 구현한 클래스의 경우, 새로운 Thread클래스를 만들어서, `Runnable`Interface를 구현한 클래스를 파라미터로 하는 생성자를 호출, 그 클래스에서 `start`Method를 호출해야 한다는 것이 다르다. (상단 소스참조)

# 4.Thread Life Cycle

## 4.1. New
Thread Class가 new를 통해 인스턴스화 된 시점의 상태를 가리킨다.

## 4.2. Runnable
Thread Instance가 `start`Method의 호출을 통해 실행될 수 있는 상태를 가리킨다.

`start`Method가 호출된다고 바로 `run`Method가 호출되는것이 아니라, scheduler에 의해서 선택되어야 `run`Method가 호출된다.

## 4.3. Blocked
실행중인 Thread가 `sleep`, `join` 혹은 CPU의 할당이 필요치 않은 입출력 연산을 할때, CPU를 다른 Thread에 양보하고 Blocked 상태가 된다. 

이 상태에서는 scheduler의 선택을 받을 수 없고, Blocked의 원인이 제거되면 Runnable상태가 된다. 입출력의 경우에는 입출력의 완료, `sleep`, `join`의 경우에는 각각 Method의 반환이 이루어지면 Runnable상태가 된다.

## 4.4. Dead
`run`Method의 실행이 완료되어, `run`Method를 빠져나오면, 그 Thread는 Dead상태가 된다. 이때, 할당받은 메모리나 Thread에 관련된 정보가 모두 사라져서, 다시 Runnable상태로 돌아가지 못한다.

# 5. 동기화
우선, 아래의 소스코드를 보자
```java
class NumInc{
	private int num = 0;
	public void increase(){	num++;}
	public int getNum(){ return num;}
}

public class ThreadTest extends Thread {
	private NumInc num;
	
	public ThreadTest(NumInc num){
		this.num = num;
	}
	
	@Override
	public void run() {
		// TODO Auto-generated method stub
		for(int i=0; i<100000000; i++)
			num.increase();
	}
	public static void main(String[] args) {
		NumInc num = new NumInc();
		ThreadTest test1 = new ThreadTest(num);
		ThreadTest test2 = new ThreadTest(num);
		ThreadTest test3 = new ThreadTest(num);
		
		test1.start();
		test2.start();
		test3.start();
		
		try{
			test1.join();
			test2.join();
			test3.join();
		}
		catch(InterruptedException e){
			e.printStackTrace();
		}
		
		System.out.println(num.getNum());
	}

}
```
3개의 Thread가 1개의 NumInc객체에 접근해서 ++연산을 100,000,000회 실행한다. 따라서 유추할 수 있는 결과값은 300,000,000이다.

하지만 결과값은 그러지 않을것이다. 한 Thread의 num.increase()호출이 끝나기 전에 다른 Thread도 호출하는 상황이 여러번 반복됐기 때문이다. 만약 저 공유객체 NumInc의 num변수가 무결성이 반드시 보장되어야 하는 변수라면, 이런식의 구조는 문제를 야기할것이 분명하며, 이런 문제를 방지하기 위해 동기화가 필요한 것이다.

## 5.1. Synchronized
synchronized 예약어를 이용하면 메소드, 혹은 소스코드의 일정 구간에 동기화 블록을 형성할 수 있고, 이렇게 만들어진 동기화 메소드 혹은 동기화 블록은 한번에 한 Thread만 접근할 수 있다.

### 5.1.1. 동기화 메소드
메소드에 synchronized 예약어를 선언해 주면 된다.

위의 소스코드의 경우에는 NumInc.increase()부분을 동기화 해 주어야 문제가 해결되므로

```java
·····
public synchronized void increase(){	
		num++;
	}
·····
```
이런 식으로 increase() 메소드에 동기화를 해주면 문제가 해결된다.


### 5.1.2 동기화 블록
메소드의 일정부분만을 동기화 해야 할 때 (위의 예 처럼, 특정 변수에 접근하는 특정 구간만을 동기화 해야할 때) 사용한다.

```java
·····
public void increase(){	
		synchronized (this) {
			num++;
		}
	}
·····
```
위의 소스코드의 경우에는 num++ 한 줄 밖에 없어 좋은 예시가 되지는 못하지만, 특정 구간만을 저런 식으로 동기화 할 수 있다.

#### 5.1.2.1. lock
lock은 '열쇠'로 이해하면 된다. JAVA의 인스턴스는 각각 하나의 열쇠를 가지고 있고, 동기화 블록에서 사용할 열쇠를 지정해 주는 것이다.

한 클래스 안에서 여러 동기화 블록을 만들때, `synchronized(this)` 만 가지고 동기화 블록을 만들면, 서로 관계가 없는 블록 (동시에 호출되어도 문제가 발생하지 않는 블록)끼리도 동기화가 되어, 성능상의 문제가 발생할 수 있다.

```java
·····
	Object key = new Object();
	
	private int num1=0;
	private int num2=0;
	
	public void addOneNum1(){
		synchronized(this){
			num1++;
		}
	}
	
	public void addOneNum2(){
		synchronized(key){
			num2++;
		}
	}
	
	public void addTwoNum1(){
		synchronized(this){
			num1+=2;
		}
	}
	
	public void addTwoNum2(){
		synchronized(key){
			num2+=2;
		}
	}
·····
```

위의 경우, `num1`과 `num2`에 각각 접근하는 메소드들 끼리 lock을 걸어주었다.