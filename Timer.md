

# Timer and TimerTask

* 태스크를 시작할때와 취소할때를 통제할수있게함.
* 처음 시작할때 타이밍을 원하는데로 할수있음. 딜레이시킨다거나..
* 스케쥴링이 목적인 Timer class 와 태스크를 감싸는데 사용하는 TimerTask 클래스가 있는데 TimerTask 안에는 실행을 위한 run() 메소드가 있다. 
* Timer 인스턴스는 여러가지 테스크를 실행할수 있으며 thread-safe 하다.
* Timer 생성자가 불리워지면 , 하나의 쓰레드를 생성하고 이것은 태스크를 스케쥴링하기위해 사용된다.

`public class Task2 {`
	`public static void main(String[] args) {`

		`TimerTask task = new TimerTask() {`
		    `@Override`
		    `public void run() {`
			`System.out.println("Hello !!!");`
		    `}`
		`};`

		`Timer timer = new Timer();`
		`long delay = 0;`
		`long inteval = 1 * 1000;`
		
		`timer.scheduleAtFixedRate(task, delay, inteval);`
	`}`
`}`
// JDK 1.3 


# ScheduledExecutorService

* 이것은 Java SE5 의  java.util.concurrent 에서 소개

* Timer들의 싱글쓰레드와 비교하여 쓰레드풀로서 실행된다.
* 처음 실행시 딜레이를 제공하며 매우 유연하다.
* 타임 인터벌을 제공하기위해  conventions 을 제공한다.
* 보다 정확한 타임 인터벌 의 태스크 수행 

 ScheduledExecutorService#scheduleAtFixedRate 를 사용하였다.

`public class Task3 {`

	`public static void main(String[] args) {`
		`Runnable runnable = new Runnable() {`
			`public void run() {`
				`System.out.println("Hello !!");`
			`}`
		`};`
		`ScheduledExecutorService service = Executors.newSingleThreadScheduledExecutor();`
		`service.scheduleAtFixedRate(runnable, 0, 1, TimeUnit.SECONDS);`
	`}`
`}`

# scheduleAtFixedRate()   /   scheduleWithFixedDelay()의   차이

service.scheduleAtFixedRate(runnable, 0, 30, TimeUnit.SECONDS);
//0   : 시작 딜레이 (바로 시작하라) 
//30  : 3초에 한번 실행 

## scheduleAtFixedRate() 
 시작딜레이시  첫번째 실행을 시작으로 지정한 차이만큼 딜레이를 가지고 반복해서  실행 한다.

## scheduleWithFixedDelay() 
시작딜레이(initialDelay) 이후 첫번째 실행을 시작으로 해당 command의 동작이 종료된 이후 다음 실행 시간까지 지정한 시간만큼 딜레이를 가지면서 반복 실행된다.

출처: http://hamait.tistory.com/211 [HAMA 블로그]