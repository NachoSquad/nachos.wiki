**EXPLANATION:**
Priority scheduling is essential in running an operating system as it allows for programs that have a certain urgency to be run first even if other operations have been entered first into the system. Such programs could include a firmware update or virus scan. 

**REQUIREMENTS:**
[Prebuilt] Must be able to add thread into a queue
Must implement some system of priority to operations
Order the queue based on priority on every mutation 
Search the highest priority operation on every free thread
[Prebuilt] Allow for a operation to execute on a free thread
Purposely allow threads with lower operations to starve (Do not implement a time priority)

**SOLUTION:**
Search the highest priority operation on every free thread
Our priority queue will work very simply and will only operate in that it will search through the queue for the next highest priority thread and release it

**IMPLEMENTATION:**
```
//Psuedocode (using javascript primitives)                              |

class PriorityQueue {
nextThread() {
/* releases the next thread in the queue */

// sort queue by thread priority
 	queue.sort((
{ priority: priorityA }, 
{ priority: priorityB }
) => priorityA - priorityB);

	return queue.pop(); // return thread the first in the queue and remove the thread from the queue
}

pickNextThread() {
/* returns the next thread without 
manipulating the queue */

	/* sort queue by thread priority */
 	queue.sort((
{ priority: priorityA }, 
{ priority: priorityB }
) => priorityA - priorityB);

/* return thread the first in the queue */
	return queue[0]; 
}
}

class ThreadState {
/* new children - these are immutable at it’s base */ 
const SynchList<PriorityQueue> currentResources;

const SynchList<PriorityQueue> waitingResources;

protected int effectivePriority = priorityMinimum;

setPriority() {
/* sets the priority of a specific thread */
if (this.priority == priority)
	return;

if (this.priority > priorityMaximum ||
	this.priority < priorityMinimum)
	return;

this.priority = priority;
}

getEffectivePriority() {
/* Get the effective priority by looking through our  
current list and seeing what the maximum priority is */
return currentResources
.map({ priority } => priority)
.reduce((a, b) => a > b);
}

waitForAccess(PriorityQueue waitQueue) {
   	/* adds the queue to the thread waitlist until we’re ready
        to go! - We want to create a cache for all waiting    
        resources
      */


	this.waitingResources.add(waitQueue);
}

acquire(PriorityQueue waitQueue) {
   	/* moves that waitQueue to our current resouce cache */
	this.waitingResources.add(waitQueue);
}

}
```