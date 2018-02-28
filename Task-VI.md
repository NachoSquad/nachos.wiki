**EXPLANATION:**
In this task moving the children across first is the priority as they create the net gain of people on Molokai. The adults can only be transferred to Molokai by exchanging spots with a child coming back. The ideal pattern would then follow to fill Molokai with as many children as possible and then begin exchanging the children with adults until all adults are on Molokai. After this a child pilot could transport all the children left on Oahu from the exchanges by dropping off to Molokai. Because of the physical limitations of the boat it can only haul a maximum of two children or adult. This creates two “resources” that these people(threads) are waiting on: the boat to transport them, and the adults are additionally constrained to have enough children on Molokai to exchange with so there is a net gain in people in Molokai. 


**Priority:** move all adults across, because they’re harder to move. It’s an even exchange when you send an adult, because an adult has to pilot the boat back. No net gain
Requirements
No busy waiting , needs to eventually end 
When two children are on the boat from Oahu to Moloki call ChildRowtoMoloki() and then call ChildRidetoMoloki() 


**What we want:**
Ferry all the children from Oahu to Moloki
Two children row from Oahu to Moloki
One child rows back to Oahu
After all children are gone, last child gets first adult
First adult goes from Oahu to Moloki and gets a new child in Moloki
New child goes from Moloki to Oahu and gets previous child on Oahu 
Both children go back from Oahu to Moloki
Repeat from 4 until no adults on Oahu
Last child on Oahu rows back to Moloki with no Adult

**IMPLEMENTATON:**
```
// we need to ensure that only one thread is on the boat at a time 
private Condition2 boatLock; 

// count variables 
private int OahuChildCount = 0; 
private int MolokiChildCount = 0; 
private int OahuAdultCount = 0; 
private int MolokiAdultCount = 0; 
private int ChildWaitingForBoat = 0;
private int ChildOnBoat = 0;

private boolean boatIsAtOahu = false;

Lock Oahu 
Lock Moloki

Private static adultOahu  = Condition(Oahu)

Private static childWaitingOnOahu  = Condition(Oahu)
Private static childWaitingOnMoloki  = Condition(Moloki)
Private static childWaitingForBoat  = Condition(Oahu)

Private Semaphore done

private boolean currentLocation; 

//when a person arrives on Moloki he can communicate number of ppl left on Oahu

private Communicator arrivalMessage; 
Private int totaltrips = 0;

static void begin(adults, children, boatgrader) {
	// initialize global variables
	OahuChildCount = children;
MolokiChildCount = 0; 
	OahuAdultCount = adults; 
MolokiAdultCount = 0;
childWaitingForBoatCount = 0;
ChildOnBoat = 0;
boatIsAtOahu = true;

children.forEach(() => {
	new KThread(new Runnable () { public void run() { ChildItinerary(); } }).setName("child" + i).fork();
})

adults.forEach(() => {
new KThread(new Runnable () { public void run() { AdultItinerary(); } }).setName("adult" + i).fork();
}

int MolokiPopulation = arrivalMessage.listen() ; 
if(MolokiPopulation == sum(children + adults) {
   done()
}
}

static void ChildItenerary() {
while (childrenOnOahu + adultsOnOahu > 1)
	Oahu.aquire();
	
	if (childrenOnOahu == 1)
		adultOahu.wake() 
// wake dis boi up if there’s only one child on molokai (only possible when we’ve shipped every child

	while childWaitingForBoat >= 2 || !boatAtOahu
		// 2 many child to boat over
		childWaitingOnOahu.sleep() 
	
	if childWaitingForBoat == 0 {
		// no children waiting
		childWaitingForBoatCount++
		childWaitingOnOahu.wake() // get sum frends
		childWaitingForBoat.sleep();
		boatgrader.ChildRideToMolokai()
		childWaitingForBoat.wake()
	 } else {
		childWaitingForBoatCount++
		childWaitingForBoat.wake()
			boatgrader.ChildRowToMolokai();
			childWaitingForBoat.sleep()
		}
	
// we left oahu
	childWaitingForBoatCount--
	childrenOnOahu--
	boatAtOahu = false;
	Oahu.release();


	// we arrive at Molokai
     
     arrivalMessage.speak ( Oahupopulation  ); 
	Molokai.aquire();
	childrenOnMolokai++;
	
	If childrenFromBoat == 1
		childrenWaitingOnMolokai.sleep();

	childrenFromBoat = 0
	Molokai.release()

	// we go back to oahu with one child to collect more
	boatgrader.ChildRowToOahu();
	Oahu.aquire();
	childrenOnOahu++
	boatAtOahu = true
	Oahu.release();
}

// check who’s on the original island
oahu.aquire()
childrenOnOahu--
oahu.release()
boatgrader.ChildRowToMolokai()
Molokai.aquire()
childrenOnMolokai++
Molokai.release();
}


static void AdultItenerary() {
Oahu.acquire();

While (childrenOnOahu > 1 || !boatAtOahu) {
	adultOahu.sleep(); /* sleep till no children or boat */
}

adultsOnOahu--;
boatAtOahu.release();
bg.AdultRowToMolokai();
islandMolokai.aquire();
adultsOnMolokai++;
childWaitingForBoat.wake() /* wake child now */
Molokai.release(); /* release this adult */
}


```



**DESIGN QUESTIONS:** 
 
_Why is it fortunate that we did not ask you to implement priority donation for_
_Semaphores?_

**A:** 
Priority donation for locks occurs when a certain thread (Thread A)  is waiting on another thread (Thread B)  to release their lock. However if Thread B has a lower priority than Thread A than it will not get the chance to release their lock. Therefore, Thread A can donate their priority to Thread B, in order to obtain the lock. In terms of semaphores, we do not know which thread is currently using the semaphore. We can not tell which thread we should donate priority to. Multiple threads could be holding the semaphore and we would need to somehow determine which thread would deserve the priority donation. 



_A student proposes to solve the boats problem by use of a counter,_
_AdultsOnOahu. Since this number isn't known initially, it will be started at zero,_
_and incremented by each adult thread before they do anything else. Is this_
_solution likely to work? Why or why not?_

**A:** 
Can’t guarantee that all threads will do this before anything else
