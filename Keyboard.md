The `keyboard` class can be found in `<jw/io/keyboard.h>`.

### Keys
All keys are defined in `<jw/io/key.h>`. To query the current state of a key, you can either use `get(key)` or `operator []` on the keyboard class. A `key_state` can either be `up`, `down` or `repeat`.  
Keys that don't have a definition in the `key` class can still be used, but they won't have a name or ascii representation. A `key` is implicitly convertible to an integer number which derives directly from its scan code.  
There are also a number of 'virtual' keys. These don't directly map to a physical key on your keyboard, but are used to keep track of the lock and modifier key states.

### Events
The keyboard offers a `key_changed` event which you can subscribe to. This involves creating a callback of the type `jw::callback<bool(jw::io::key, jw::io::key_state)>`. To subscribe or unsubscribe, use the `+=` or `-=` operators on the event with your callback function. The event is fired once for each key that changes state, including virtual keys.

### Auto-update mode
By default, you must call the `update()` function on the keyboard periodically to check for changed keys and fire the appropriate events. This is mostly useful when processing I/O at fixed intervals, eg. for each displayed frame.  
The auto-update mode is enabled by calling `auto_update(true)` on the keyboard class. This launches a new thread from the keyboard interface's irq handler whenever new scan codes arrive. You must still call `jw::thread::yield()` periodically to allow this thread to run.

### Using `std::cin`
The `keyboard` class takes exclusive control over the keyboard, so `std::cin` will no longer receive any characters. To use it again, you must redirect `std::cin` to a streambuf tied to the keyboard class. Calling `keyboard.redirect_cin()` does this for you.  
Note that redirection requires auto-update mode to work, so calling `redirect_cin()` will implicitly enable it.

### Exceptions
Since there is only one physical keyboard, you may only create one instance of the `keyboard` class. Creating a second instance will throw `std::runtime_error`.  
Exceptions thrown from event handlers are rethrown from `update()`. When auto-update mode is enabled, these exceptions are rethrown on the main thread.

## Example
```cpp
using namespace jw;
using namespace jw::io;

keyboard keyb { };
callback kb_event { [&keyb](key k, key_state s)
{
    if (s.is_down())
        std::cout << "You pressed ";
    else
        std::cout << "You released ";
    std::cout << k.name();
    char c = k.to_ascii(keyb);
    if (c >= 0x20)
        std::cout << " (ascii: " << c << ")";
    std::cout << std::endl;
    return true;
}};
keyb.key_changed += kb_event;   // subscribe to the keyboard's event
keyb.auto_update(true);         // automatically launch a thread when new scancodes arrive

thread::yield_while([&] { return not keyb[key::esc] });
```