## What are timers and delays?
* Timers are functions that allow you to execute a function when the specified period of time has passed by using a listener function.
* Delays make the kernel wait for a specified period of time before resuming execution.

## How to create a new timer
To create a new timer you have to include the header ``<timer.h>`` in your program. The function used to create a new timer is ``void start_timer(float time, void (*listener)())``, where ``time`` is the amount of time to wait and ``listener`` is the function to execute when the timer is done. The function doesn't return any value.

Example of a kernel program:
```
#include <timer.h>
#include <hal.h>

// Define the listener function
void timerListener() {
   kprint("timer is done \n");
}

void prog_main() {
  start_timer(15, timerListener);  // Start a 15 second timer
}
// Output: timer is done
``` 

> Note: Since the kernel doesn't support multi-tasking yet, timers will act as delays with the exception that they will execute a function at the end.

## Delays
To add a delay to your program you should include the header ``<time.h>`` in your program. The function used to create a new delay is ``delay(float time)`` where ``time`` is the amount of time to wait before resuming execution of the program. This function has no return value.
Example of a kernel program:
```
#include <timer.h>
#include <hal.h>

void prog_main() {
  delay(15);  // Delay execution for 15 seconds.
  kprint("Resuming execution \n");
}
// Output: (after 15 seconds) Resuming execution.
```

## System timer related functions
* ``size_t readSystemTime()``: Returns the current system time (in CPU ticks). To use it include ``<hal.h>``.