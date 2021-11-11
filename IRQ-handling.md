To define an IRQ handler in your program, use `jw::dpmi::irq_handler`, found in `<jw/dpmi/irq.h>`. Since the interrupt handler is a `std::function`, you can pass any function to the constructor, including class member functions or lambda functions.  
When your handler routine has decided it can handle this interrupt, call `jw::dpmi::irq_handler::acknowledge()` to acknowledge the IRQ.

## Flags
The `irq_handler` constructor takes an optional `irq_config_flags` argument. Currently the following flags are defined:  
```cpp
// Always call this handler, even if the interrupt has already been acknowledged by a previous handler in the chain.
always_call = 0b1,

// Always chain to the default handler (usually provided by the host). Default behaviour is to chain only if the interupt has not been acknowledged.
// Note that the default handler will always enable interrupts, which makes the no_interrupts option less effective.
// This option effectively implies no_reentry and no_auto_eoi. 
always_chain = 0b10,

// Don't automatically send an End Of Interrupt for this IRQ. The first call to acknowledge() will send the EOI.
// Default behaviour is to EOI before calling any handlers, allowing interruption by lower-priority IRQs.
no_auto_eoi = 0b100,

// Mask the current IRQ while it is being serviced, preventing re-entry.
no_reentry = 0b1000,

// Mask all interrupts while this IRQ is being serviced, preventing further interruption.
no_interrupts = 0b10000
```

## What IRQ handlers can't do
There are some special precautions you need to take in interrupt code.  
* **Don't call DOS (`int 0x21`)**, or do anything that may involve calling it. This includes disk and console I/O. The DOS syscall is not re-entrant. The exception to this rule is when a serious error occurs. It's better to try and print a helpful message (and potentially crash), rather than crashing outright with no warning.
* **Don't allocate any memory**. The allocation functions `malloc` is not re-entrant either, and accessing uninitialized memory may cause page faults. `new`, however, is safe to use.
* **Don't cause page faults**. Recovering from a page fault involves disk access, which is forbidden in interrupt context. The solution to this is to 'lock' any memory your IRQ handler may access, so that it can't be paged out.

### Locking memory
All static code and data is automatically locked on entry, `main()` does this for you by passing an option to the djgpp runtime library. There are several ways to lock dynamically allocated and stack memory. These are found in `<jw/dpmi/lock.h>` and `<jw/dpmi/alloc.h>`:
* `jw::dpmi::data_lock`:  
The most basic lock. When all you have is a pointer and its size, this is your only option. You shouldn't need to use this, in most cases.
* `jw::dpmi::class_lock`:  
Any `class` or `struct` that derives from this, with itself as template argument, is automatically locked wherever it is allocated.
* `jw::dpmi::locking_allocator`:  
This is a variant on the `std::allocator` used by STL containers. It simply locks any memory it allocates, making STL containers safe to read (but not write) from interrupt context.
* `jw::dpmi::locked_pool_allocator`:  
Another allocator, which allocates from a fixed-size locked memory pool. Using this enables you to read and write to STL containers from an interrupt handler.
* `operator new`: This is now safe to use, to a certain extent. It allocates from a pre-allocated memory pool when in interrupt context. The pool size is dictated by `jw::config::interrupt_initial_memory_pool`.

### How to tell if you're in an interrupt context
Two functions are provided for this purpose, found in `<jw/dpmi/irq_check.h>`. The first is `jw::dpmi::in_irq_context()`, which returns `true` when an IRQ (or CPU exception) is currently being handled. The second is `jw::dpmi::throw_if_irq()`, which throws an exception in that case.  
Note that these functions are only effective when using `jw::dpmi::irq_handler` and `jw::dpmi::exception_handler`, since they keep count of how many times they've been entered.

## Example
```cpp
namespace dpmi = jw::dpmi;

class my_timer : dpmi::class_lock<my_timer>
{
    std::atomic<std::uint32_t> count { 0 };
    
    dpmi::irq_handler irq { [this]()
    {
        ++count;
        dpmi::irq_handler::acknowledge()
    }, dpmi::irq_config_flags::always_call };
    
public:
    my_timer()
    {
        irq.set_irq(0); // Timer IRQ
        irq.enable();
    }
    
    void print_count()
    {
        std::cout << "Counter: " << count << std::endl;
    }
};
```