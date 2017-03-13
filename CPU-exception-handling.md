Handling CPU exceptions is somewhat similar to handling IRQs. You can use the `jw::dpmi::exception_handler` class, found in `<jw/dpmi/cpu_exception.h>`. The constructor takes an exception number and a function, which is your exception handling routine. As with IRQs, the handler is a `std::function`, which means you can also use class member functions or lambdas.

Your exception handler function should be of the form `bool (jw::dpmi::exception_frame*, bool)`. The first argument is a pointer to an exception frame on the stack, which you may modify. The second argument specifies the type of the exception frame.

There are two types of exception frames, `new_exception_frame` and `old_exception_frame`. These are passed by DPMI 1.0 and 0.9 hosts, respectively. When the second (`bool`) argument is true, it is the new type, and you can cast the first argument to a `new_exception_frame*`.

Your exception handler returns `true` when the exception was successfully dealt with. If you return `false`, the next exception handler will be called instead.

## Precautions
Exceptions are quite similar to IRQs, in terms of what you can and cannot do in an exception context. See the relevant section on the [[IRQ handling]] page for more information.

## Example
This is a real-world example (from `src/fpu.cpp`), which traps a General Protection fault to test if we can access the `CR0` register.
```
volatile bool cr0_allowed = true; // volatile, since gcc can't tell if this value ever changes
bool cr0_access_known = false;
bool test_cr0_access()
{
    if (!cr0_access_known)
    {
        dpmi::exception_handler exc { 0x0d, [](exception_frame* frame, bool) // Trap GP fault (exception 0D)
        {
            cr0_allowed = false; // Accessing CR0 caused a fault
            frame->fault_address.offset += 3; // Skip over the offending instruction
            return true;
        } };

        asm volatile(
            "mov eax, cr0;" // Both instructions are 3 bytes long
            "mov cr0, eax;"
            :::"eax");

        cr0_access_known = true;
    }
    return cr0_allowed;
}
```