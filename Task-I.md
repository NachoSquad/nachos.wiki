**EXPLANATION**: 
The join method will force a thread to fully complete its execution. It will stop other threads from executing until the joined thread dies. Our join implementation will initialize a new thread queue for thread execution which will acquire joined thread. 
If the joined thread does not finish executing because it needs to wait for a certain condition then we will run the next thread and wait for thread to become ready to execute. 
Requirements: A thread must only call KThread.join() once. When join() is called twice or more, it’s undefined and is not guaranteed to return

**TEST CASES:**
* Forking Thread  ( t2 ) 
* Forking Thread ( test thread ) 

**IMPLEMENTATION**: 
```
//psuedocode

 private ThreadQueue joinQueue = null; 
   join() {

   //disable interrupts 
   //joined thread needs to finish without any interruptions and return immediately after finishing
     
       disable interrupts; 

   //initialize a queue for the joined threads to execute on if it doesn’t already exist 
     if joinQueue EQUALS null  {
          joinQueue = ThreadedKernel.scheduler.newThreadQueue(true);
          joinQueue acquire's this (holder);
     }

   //caller is currently waiting for condition and make sure that this is the currentThread 
     if currentThread is not equal to this AND status not equal to statusFinished {
          joinQueue waitForAccess (currentThread); 
          currentThread.sleep(); //change status to “blocked” -> run next thread
     }
    //when status is equal to statusfinished, return
    //when it is the current thread, throw exception
          
          re-enable interrupts 
     }
```