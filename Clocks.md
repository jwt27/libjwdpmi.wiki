All three clocks generally available on x86 machines - PIT, RTC, and RDTSC - are accessible through `jw::chrono`, found in `<jw/chrono/chrono.h>`. Their interface is identical to the clocks in `std::chrono` (which in libstdc++ all use the PIT at 18.2Hz).

## Real-Time Clock
The RTC is accessed through `jw::chrono::rtc`, and is always available. Its epoch is 1970-01-01 (unix time), and has a one-second resolution by default. You can increase its resolution by calling `jw::chrono::chrono::setup_rtc(bool enable, std::uint8_t freq_shift)`, to enable its IRQ.

## Programmable Interval Timer
The PIT is accessed through `jw::chrono::pit` and enabled by calling `jw::chrono::chrono::setup_pit(bool enable, std::uint32_t freq_divider)`.  
When disabled, this timer is an alias of `std::chrono::steady_clock`. Once enabled, the clocks in `std::chrono` will no longer work.

## Time Stamp Counter
The TSC is accessed from `jw::chrono::tsc`. This clock requires either the PIT or RTC IRQs to be enabled, so it has a reference to synchronize to.  
When disabled, this timer is an alias of `std::chrono::high_resolution_clock`.