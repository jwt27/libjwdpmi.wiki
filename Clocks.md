All three clocks generally available on x86 machines - PIT, RTC, and RDTSC - are accessible through `jw::chrono`, found in `<jw/chrono/chrono.h>`. Their interface is identical to the clocks in `std::chrono` (which in libstdc++ all use the PIT at 18.2Hz).

## Real-Time Clock
The RTC is accessed through `jw::chrono::rtc`, and is always available. Its epoch is 1970-01-01 (unix time), and has a one-second resolution by default. You can increase its resolution by calling `jw::chrono::setup::setup_rtc(bool enable, std::uint8_t freq_shift)`, to enable its IRQ.
The second argument of the setup function is a shift value, ranging from 1 to 15. The final frequency is calculated by:
```
freq = 0x8000 >> (shift - 1)
```
In practice, the minimum stable shift value is 3, providing a resolution of 122µs.
After changing the IRQ frequency, `now()` may return inaccurate values (slightly in the past) for up to 1 second after calling the setup function.

## Programmable Interval Timer
The PIT is accessed through `jw::chrono::pit` and enabled by calling `jw::chrono::setup::setup_pit(bool enable, std::uint32_t freq_divisor)`. This clock is immediately stable after calling the setup function. Calling it a second time will invalidate all previous time points.  
This timer is also accessible through `std::chrono::steady_clock`.  
Its interrupt frequency is calculated as follows:
```
freq = 1194375.0 / 1.001 / divisor
```
Where the divisor may be a value between 1 and 32768, providing a resolution range from 27.5ms to 838ns. Note that this only affects the frequency of IRQ0, the value returned by `now()` always has a resolution of approximately 838ns.

## Time Stamp Counter
The TSC is accessed from `jw::chrono::tsc`. This clock requires either the PIT or RTC IRQs to be enabled, so it has a reference to synchronize to. It provides the highest resolution of all clocks, being equal to the cpu frequency, but its accuracy varies. It calculates a moving average of the time interval between each interrupt to provide some stability. You can change the number of samples to average over, or the synchronization source, by calling `jw::chrono::setup::setup_tsc(std::size_t num_samples, tsc_reference ref)`. A `tsc_reference` value of `none` will leave its reference unchanged, and likewise, `num_samples == 0` will not change the sample count. The preferred reference is ignored when only one clock IRQ is enabled.  
The value returned by `now()` is undefined until at least two synchronization interrupts have occured. The sample size can be adjusted on-the-fly with no ill effects.  
This timer is also accessible through `std::chrono::high_resolution_clock`. It is not available on 486 and 386 processors.

## Using IRQs 0 and 8
Once the PIT or RTC have been enabled, you are free to hook their IRQs too. Just make sure to pass `always_call` as config flag, or else your interrupt handler will be skipped.