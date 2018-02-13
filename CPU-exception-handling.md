Handling CPU exceptions is somewhat similar to handling IRQs. You can use the `jw::dpmi::exception_handler` class, found in `<jw/dpmi/cpu_exception.h>`. The constructor takes an exception number and a function, which is your exception handling routine. As with IRQs, the handler is a `std::function`, which means you can also use class member functions or lambdas.

The function signature of your exception handler should be `bool (jw::dpmi::cpu_registers*, jw::dpmi::exception_frame*, bool)`. The first argument is a pointer to a struct containing the CPU registers at the point of exception. The second argument is a pointer to an exception information frame on the stack. The final argument specifies the type of the exception frame.

There are two types of exception frames, `new_exception_frame` and `old_exception_frame`. These are passed by DPMI 1.0 and 0.9 hosts, respectively. When the second (`bool`) argument is true, it is the new type, and you can cast the second argument to a `new_exception_frame*`.

Your exception handler returns `true` when the exception was successfully dealt with. If you return `false`, the next exception handler will be called instead.

## Precautions
Exceptions are quite similar to IRQs, in terms of what you can and cannot do in an exception context. See the relevant section on the [[IRQ handling]] page for more information.  
Some things you definitely can't do in an exception handler include terminating, and launching threads.

## Throwing C++ exceptions from a CPU exception handler.
By default, jwdpmi will set up handlers for all exceptions, which throw C++ exceptions from the point where the exception occured. You can enable or disable this behaviour by changing a flag in `jwdpmi_config.h`. To use these 'non-call-exceptions', you must compile with the following flags: `-fnon-call-exceptions -fasynchronous-unwind-tables`.  
The idea is nice in theory, but in practice these non-call exceptions are difficult to use, due to a bug in gcc. You may be able to catch these exceptions sometimes, but most of the time they will result in calling `std::terminate()`. Still this isn't much different from not using non-call exceptions at all.

Side note: if you ever see these being thrown inside a library function marked as `noexcept`, please let me know by submitting a bug report.

## Example
This is a real-world example (from `src/fpu.cpp`), which traps a General Protection fault to test if we can access the `CR0` register.
```
volatile bool cr0_allowed = true; // volatile, since gcc can't tell if this value ever changes
bool cr0_access_known = false;
bool test_cr0_access()
{
    if (!cr0_access_known)
    {
        // Trap GP fault (exception 0D)
        dpmi::exception_handler exc { 0x0d, [](cpu_registers*, exception_frame* frame, bool)
        {
            cr0_allowed = false;              // Accessing CR0 caused a fault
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