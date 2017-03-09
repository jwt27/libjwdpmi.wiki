Handling CPU exceptions is somewhat similar to handling IRQs. You can use the `jw::dpmi::exception_handler` class, found in `<jw/dpmi/cpu_exception.h>`. The constructor takes an exception number and a function, which is your exception handling routine.

Your exception handler function should be of the form `bool (jw::dpmi::exception_frame*, bool)`. The first argument is a pointer to an exception frame on the stack, which you may modify. The second argument specifies the type of the exception frame.

There are two types of exception frames, `new_exception_frame` and `old_exception_frame`. These are passed by DPMI 1.0 and 0.9 hosts, respectively. When the second (`bool`) argument is true, it is the new type, and you can cast the first argument to a `new_exception_frame*`.

Your exception handler returns `true` when the exception was successfully dealt with. If you return `false`, the next exception handler will be called instead.