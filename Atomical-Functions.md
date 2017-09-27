Atomical functions are useful when you need some code to be executed in one instruction with a guarantee that its execution won't be interrupted. Although these kinds of functions are supported in JSLK, for now, it's not recommended to use them unless necessary and to use them only in functions that are quick to execute, else the interrupt latency and kernel´s performance can be decreased.

## How to use them
To create an atomical function in kernel mode, the ``<hal.h>`` header file must be included. Inside of the function body, you should call ``atomicalStart()`` before the atomical code begins and ``atomicalRelease()``when it ends.
For example:
```
#include <hal.h>

void foo() {
  atomicalStart();
  // This part of the code is atomical
  ...
  ...
  ...
  atomicalRelease();
  // back to normal!
}
```

## Possible bugs
* If you fail to call ``atomicalRelease()`` at the end of a function or the function takes too much time to execute the kernel may freeze or interrupts might stop working.