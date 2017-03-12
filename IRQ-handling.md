To define an IRQ handler in your program, use `jw::dpmi::irq_handler`, found in `<jw/dpmi/irq.h>`. Since the interrupt handler is a `std::function`, you can pass any function to the constructor, even class member functions or lambda functions. Your IRQ handler takes one argument, which is a `void()` function pointer. When your handler routine has decided it can handle this interrupt, call this pointer to acknowledge the IRQ. This is what enables IRQ sharing.

## Flags
The `irq_handler` constructor takes an optional `irq_config_flags` argument. Currently the following flags are defined:  
```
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
* **Don't call `int 0x21`**, or do anything that may involve calling it. This includes disk and console I/O. The DOS syscall is not re-entrant. The exception to this rule is when a serious error occurs. It's better to try and print a helpful message (and potentially crash), rather than crashing outright with no warning.
* **Don't allocate any memory**. The allocation functions `malloc`/`new`/etc are not re-entrant either, and accessing uninitialized memory may cause page faults. Which brings us to the next point...
* **Don't cause page faults**. Recovering from a page fault involves disk access, which is forbidden in interrupt context. 

## Example
```
class my_timer : jw::dpmi::class_lock<my_timer>
{
    std::atomic<std::uint32_t> count { 0 };
    
    jw::dpmi::irq_handler irq { [this](auto* ack)
    {
        ++count;
        ack();
    }, jw::dpmi::irq_config_flags::always_call };
    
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