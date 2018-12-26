![](https://www.edrawsoft.com/templates/images/login-uml-sequence.png)


https://www.slideshare.net/Byungwook/1-61487378 


* 신뢰성 : 정확한 Time에 실행되어야 함
* 유지보수성 - 기능적 확장 유연성 : 
  * 다양한 Job 유형에 대응 할 수 있어야 한다.
  * 다양한 Trigger 조건을 수용할 수 있어야 한다.
  * 다양한 Source로 부터 Job 정보 (Job Descriptor)를 설정할 수 있도록 한다.  
* 사용성 
  * crontab 지정을 통해 주기적 실행이 되도록 한다. 
* Fault Tolerance 
  * Job 상호간 간섭을 배제한다. 

* UML Class Diagram
  * http://raisonde.tistory.com/entry/UML-Class-Diagram%EC%9D%98-%EA%B5%AC%EC%84%B1%EA%B3%BC-%EC%98%88%EC%A0%9C
  * http://chanlee.tistory.com/entry/uml-practice-class

* https://github.com/jmrozanec/cron-utils-examples/blob/master/src/main/java/com/cronutils/example/CronUtilsExamples.java

* http://cron-parser.com/

* IJobDescriptor
  * +isStartedAt(long passedTime, long schedulerStartTime)
  * +getRunningInstanceCount(long passedTime, long schedulerStartTime)