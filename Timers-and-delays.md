## What are timers and delays?
* Timers are functions that allow you to execute a function when the specified period of time has passed by using a listener function.
* Delays make the kernel wait for a specified period of time before resuming execution.

## How to create a new timer
To create a new timer you have to include the header ``<timer.h>`` in your program. The function used to create a new timer is ``void start_timer(float time, void (*listener)())``, where ``time`` is the amount of time to wait and ``listener`` is the function to execute when the timer is done. The function doesn't return any value.

Example:
```
#include <timer.h>
#include <hal.h>

// Define the listener function
void timerListener() {
   kprint("timer is done \n");
}

void main() {
  start_timer(15, timerListener);  // Start a 15 second timer
}
// Output: timer is done
``` 

> Note: Since the kernel doesn't support multi-tasking yet, timers will act as delays with the exception that they execute a function.