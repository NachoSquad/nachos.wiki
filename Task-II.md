**EXPLANATION:**
This this task condition variables will be essential for thread synchronization. While waiting for a condition/occurrence, a thread can (sleep) place itself on a ThreadQueue and once the condition is satisfied the thread can be woken from the ThreadQueue. A single abstract lock keeps this system in order. A lock can be held by only one thread at a time. If a thread wants to access a certain resource it must acquire a lock first. If a thread is unable to acquire a lock it must wait until the lock becomes available ie.(is released)

**TEST CASES:** 
* Test condition variables using a few threads 
* Test condition variables using many threads 

**IMPLEMENTATION:** 
```
//psuedocode below

private SynchList queue for sleeping threads;
private Lock conditionLock; // lock 

sleep function: 
    Lib.assertTrue(conditionLock isHeldByCurrentThread);
  
    //need to do disable interrupts to ensure completion	
    boolean interruptStatus = disable interrupts; 
    release conditionLock();
  
    zzzQueue.add(KThread.currentThread()); //the current thread that is "sleep"
    KThread sleep(); // (statusBlocked + runs the next thread) 
    Machine interrupt restore;
    conditionLock acquire(); //current thread gets the lock 

wake function: 
    //
    Lib.assertTrue(conditionLock isHeldByCurrentThread());
    boolean interruptStatus = Machine interrupt disable; 
    
    KThread waked_thread = zzzQueue.removeFirst(); //sleep thread will get removed first
    waked_thread.ready(); //thread is ready to execute  
    Machine interrupt().restore(interruptStatus);
    wakeAll(): //no thread gets left behind all threads woken up

    Lib.assertTrue(conditionLock.isHeldByCurrentThread());
     while( ! zzzQueue.equals(null) ) { 
        wake(); 
    }
```