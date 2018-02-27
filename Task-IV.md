**EXPLANATION:**
In this task we are going to implement the communicator class with operations void speak(int word) and int listen(). In order for us to do this we will have to create an initial data structure with condition variables. We know that multiple threads can be waiting to speak and listen but there should never be a time when multiple threads are waiting to speak AND listen. Also we will be using an advisory lock to prevent multiple threads from accessing a resource at the same time. We want each thread cooperating in gaining and releasing locks. 
NOTE: A single Communicator object can have multiple speakers+listeners but they all share one lock.

**TEST CASES:**
Will test the Communicator with several speakers/listeners 
Will test Communicator with more speakers/listeners and more messages

**IMPLEMENTATION:**
```
 //NEW VARIABLES
 private Lock communicationLock;  
 private Condition2 currentSpeaker; 
 private Condition2 currentListener; 
 private int speakerCount = 0; // keep track of # of speakers
 private int listenerCount = 0;      //  and # of listeners 
 private int message = 0; 
 private boolean messageAvailable; 

public void speak(int word) {
   //acquire the lock 
   communicationLock.acquire; 
  speakerCount++;
 
  //first we need to wait until a listener is available check now 
  while (listenerCount == 0) {
    currentSpeaker.sleep(); 
  }
  
//now we should have an available listener (listenerCount > 0 )

  //transmit 
  this.message = word; 
  //confirmation to the listener that we have a message 
   messageAvailable = true; 
  currentListener.wake();
  --speakerCount; 
  communicationLock.release();  
}

public int listen() {
  communicationLock.acquire(); 
  listenerCount++; 

// wait until a message is available for us to listen 
while(messageAvailable == false) { 
  currentListener.sleep(); 
}
  currentSpeaker.wake();
  //now a word must be available for us to listen to
  int receivedMessage = this.message

  //transmission completed 
  messageAvailable = false; 
  --listenerCount; 
  communicationLock.release(); 

  //return the message
  return receivedMessage; 
}
```