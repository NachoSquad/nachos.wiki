**EXPLANATION:**
We have to keep in mind that there is no requirement that the thread has to woken up after it is called. That is why we have the Alarm.java to designate a time when it HAS to wake up. We are b basically designating times for the different threads that are sleeping/running about to be sleep/woken up. Also we have to be sure there is no BUSY-WAITING. 

**TEST CASES:**
* fork several threads, invoke waitUntil with different time amount
* we can look to verify that each thread waits at least a minimum amount time and wake up at a certain time 

**IMPLEMENTATION:**
```
//pseudocode 
/**
 this class uses the hardwares timer and allows threads to sleep until a time where they 
 need to be woken up
 We need to use a data structure to hold the time and priority of the thread
*/

Public Alarm(){
//create a new alarm and set the machines timer interrupt handler to the alarms callback

Machine.timer().setInterruptHandler(new Runnable() {
//initialize a runnable object to wrap run() in.
//invoke this.timerInterrupt by running run()
	public void run() { timerInterrupt(); }

//using a runnable object as the argument	 
Machine.timer().setInterruptHandler
}

/**
 will start by nachos machine timer approximately every 500 clock ticks
 which causes the current threads to yield until a thread is ready
 if the threads in waiting queue are ready then yield the current thread and force //context switch to the ready thread
*/

Public void timerInterrupt(){
	if(thread in waiting queue is ready){
		KThread.currentThread().yield();
		Put the ready thread in the ready queue 
	}
}

//put current thread to sleep for at least x ticks. The thread will be woken up during the //first timer   interrupt 
public void waitUntil(long x) {
  //x is the minimum number of clock ticks to wait 
  (current time)>=(Machine.timer.getTime() + x) 

 //current time +wait time = due time
 put current thread into waiting queue
 Put due time into waiting queue
 
 then put current thread to sleep 
 }
```