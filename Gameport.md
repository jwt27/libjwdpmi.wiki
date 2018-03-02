The game port is one of the few standardized methods to get analog input on the PC. The typical use is for joysticks and other game controllers, but with the circuitry being so simple, it's trivial to build custom contollers with up to 4 analog pots and 4 digital buttons.

The gameport interface is located in header `<jw/io/gameport.h>` and consists of a single templated class: `jw::io::gameport<Clock>`.

## Timing

Since the game port is not connected to an interrupt, its accuracy and resolution depends entirely on the poll rate. The resistance inside the joystick, combined with a capacitor on the sound card, forms a simple RC timing circuit.

In practice, I've seen joystick timing caps on sound cards range from 3.3 - 56nF, with the most common value being 10nF. A 2.2k resistor is typically connected in series with the input. Joysticks themselves are said to generally use a 0-100k pot, but this is also highly variable. Expect to see maximum values ranging from 50-200k.
Some joysticks only use part of the full range, and don't go all the way down to 0 ohm. These are potentially more accurate and easier to work with, since their timing is far less critical near the top and left sides. Some also use different pot ranges for each axis. For example, one Thrustmaster I have here measures `X = 15k...96k` and `Y = 40k...123k`.

### How fast is fast enough?

Given these values, we can make some worst-case estimates about the required poll rate:  
The pulse width of a 555 monostable multivibrator, as used in game port circuits, is given by `1.1RC`.

Say we have a joystick with a maximum resistance value of 200k on one axis, connected to a sound card with 56nF timing caps.  
Our timing loop can be expected to take `1.1 * (200k + 2.2k) * 56n = 12.46ms`. That is almost as long as one video frame at 70Hz!

On the other extreme, say we have a joystick with 0-100k pots, and the timing caps on the sound card are 3.3nF.  
Depending on the joystick position, the time our polling loop takes can vary from `1.1 * (0 + 2.2k) * 3.3n = 7.986µs` to `1.1 * (100k + 2.2k) * 3.3n = 370.986µs`.  
Now let's say you want to perform this polling on the timer interrupt. What frequency does it need to run at?  
For 8-bit resolution, divide the time variance into 256 steps: `(370.986µ - 7.986µ) / 2^8 = 1.418µs`. That's a frequency of `1 / 1.418µ = ~705kHz`!  
And it only gets worse for higher resolutions. Say you want to use this joystick as midi controller, ideally with full 14-bit resolution. You'd need an interrupt rate of ~45MHz to get there. It should be obvious that these frequencies are highly impractical, if not impossible to achieve. Then again, we're talking worst-case scenarios here, so you may end up with workable poll frequencies in practice.

### What does all this mean for my program?

Given the highly variable numbers we saw above, jwdpmi provides several methods to poll the joystick port, and you get to decide which one to use.

* First, there's the obvious one: a busy loop. This provides the highest possible resolution and accuracy, at the expense of slowing down your whole program. If the user has a particularly unlucky combination of joystick pots and timing caps, you may end up spending most of your time in the polling loop, grinding your whole program down to a halt.

* The next option is to poll on a timer interrupt. This option provides a steady resolution, but as we've seen previously, you may end up with unworkable interrupt frequencies. You can choose either `pit_irq` or `rtc_irq`, depending on the timer you want to use.

* Last, you can choose to poll on a dedicated thread. This is arguably the nicest and most versatile option, but its accuracy and resolution (or if it even works at all) depend on the number of threads you have running, how often they call `yield()`, and the user's CPU speed.

Since the best option depends on the user's hardware configuration, you may want to decide the polling strategy at runtime.

## Calibration

To determine the timing values and polling strategy to use, you will need to write a calibration routine.

First, enable one of the timer interrupts by calling `jw::chrono::setup::setup_pit()` or `jw::chrono::setup::setup_rtc()` (see [[Clocks]]). When using the (default and recommended) `chrono::tsc` clock for timing, make sure this clock is fully stabilized, by ensuring there is some delay between its initialization and your calibration routine.

Then create a `jw::io::gameport` object using the `busy_loop` strategy. Leave the `calibration` values at their defaults for now, and make sure to disable any axes that are not present.

Next, ask the user to move their controller around in full circles (or squares). While doing this, call `get_raw()` to poll the game port and return the raw time intervals. Record the minimum and maximum values for each axis.

Tell the user to press a button when done. Using the duration values you recorded, you can determine a possible interrupt rate, and reconfigure the timer with another call to `setup_pit()` or `setup_rtc()`. Alternatively, you can skip this step and simply use the `thread` or `busy_loop` strategy.

Now, destroy the temporary `gameport` object, then recreate it with the `poll_strategy` of your choice. For the `calibration` values, use the minimum and maximum raw timestamp values you recorded earlier.

And you're done! From here on you can call `get()` to return normalized floating point values for each axis.

### Example
```
using namespace jw;
using namespace std::chrono_literals;
chrono::setup::setup_pit(true, 0x1000);
chrono::setup::setup_tsc(10000);

std::cout << "synchronizing timer...\n";
thread::yield_for(2s);

io::gameport<>::config gameport_cfg { };
gameport_cfg.enable.x1 = false;
gameport_cfg.enable.y1 = false;

std::cout << "calibrate joystick, press fire when done.\n";
{
    io::gameport<> joystick { gameport_cfg };
    std::swap(gameport_cfg.calibration.x0_max, gameport_cfg.calibration.x0_min);
    std::swap(gameport_cfg.calibration.y0_max, gameport_cfg.calibration.y0_min);
    while (true)
    {
        auto raw = joystick.get_raw();
        gameport_cfg.calibration.x0_min = std::min(gameport_cfg.calibration.x0_min, raw.x0);
        gameport_cfg.calibration.y0_min = std::min(gameport_cfg.calibration.y0_min, raw.y0);
        gameport_cfg.calibration.x0_max = std::max(gameport_cfg.calibration.x0_max, raw.x0);
        gameport_cfg.calibration.y0_max = std::max(gameport_cfg.calibration.y0_max, raw.y0);

        auto [a0, b0, a1, b1] = joystick.buttons();
        if (a0 or b0 or a1 or b1) break;
    }
}

gameport_cfg.strategy = io::gameport<>::poll_strategy::thread;
io::gameport<> joystick { gameport_cfg };

/* ... */
```