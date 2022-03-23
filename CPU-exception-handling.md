Handling CPU exceptions is somewhat similar to handling IRQs. You use the `jw::dpmi::exception_handler` class, found in `<jw/dpmi/cpu_exception.h>`. The constructor takes an exception number and a function, which is your exception handling routine. As with IRQs, the handler is a `jw::function`, which means you can also use class member functions or lambdas.

The function signature of your exception handler should be
```c++
bool (const jw::dpmi::exception_info&)
```
This `exception_info` struct contains pointers to the cpu registers and
exception frame, and a `bool` that determines which type of exception frame has
been received.

There are two types of exception frames, `dpmi10_exception_frame` and
`dpmi09_exception_frame`. These are produced by DPMI 1.0 and 0.9 hosts,
respectively. When `is_dpmi10_frame` is true, you can access the additional
DPMI 1.0 fields by casting the frame pointer:

```c++
bool my_exception_handler(const dpmi::exception_info& info)
{
    if (info.is_dpmi10_frame)
    {
        auto* frame = static_cast<dpmi::dpmi10_exception_frame*>(info.frame);
        // ...
```

Your exception handler returns `true` when the exception was successfully dealt
with. If you return `false`, the next exception handler will be called instead.

## Precautions
Exceptions are quite similar to IRQs, in terms of what you can and cannot do in an exception context. See the relevant section on the [[IRQ handling]] page for more information.  
Some things you definitely can't do in an exception handler include terminating, and launching threads.

## Throwing C++ exceptions from a CPU exception handler.
By default, jwdpmi will set up handlers for all exceptions, which throw C++ exceptions from the point where the exception occured. You can enable or disable this behaviour by changing a flag in `jwdpmi_config.h`. To use these 'non-call-exceptions', you must compile with the following flags: `-fnon-call-exceptions -fasynchronous-unwind-tables`.

Side note: if you ever see these being thrown inside a library function marked as `noexcept`, please let me know by submitting a bug report.

## Example
The following example traps a General Protection fault to test if we can access the `CR0` register.
```c++
namespace dpmi = jw::dpmi;

bool test_cr0_access()
{
    static bool cr0_allowed = true;
    static bool cr0_access_known = false;
    if (not cr0_access_known)
    {
        // Trap GP fault (exception 0D)
        dpmi::exception_handler exc { dpmi::exception_num::general_protection_fault,
        [](dpmi::exception_info& info)
        {
            cr0_allowed = false;                   // Accessing CR0 caused a fault
            info.frame->fault_address.offset += 3; // Skip over the offending instruction
            return true;
        } };

        asm volatile
        (
            "mov eax, cr0;" // Both instructions are 3 bytes long
            "mov cr0, eax;"
            ::: "eax", "memory"
        );

        cr0_access_known = true;
    }
    return cr0_allowed;
}
```