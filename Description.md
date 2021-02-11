

**### Future Work/Constraints:**
* In the Subscribe to Newsletter, the success case must have a cleaning phase (unsubscribe) first in order to be able to use the same email again. This could be done via API call.
* I used wait as a step. Always after adding to the cart. The reason for this is because the framework acts very fast and sometimes doesn’t recognize that action. Thread.sleep usage is a bad programming practice, because:
* We have to specify a specific time in advance. Let’s imagine 5 seconds:
* if the element shows up in 2 secs, I’ve just waited 3 secs for nothing. This may impact general performance.
* There’s no guarantee that the 5 secs will be enough.
* The  best solution would be to wait for the temporary modal/alert to show up. I can discuss this approach in an eventual next stage. I wasn’t able to implement it due to time constraints.