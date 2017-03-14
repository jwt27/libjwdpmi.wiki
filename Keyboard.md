The `jw::io::keyboard` class can be found in `<jw/io/keyboard.h>`. Its constructor takes a `std::shared_ptr` to a `jw::io::keyboard_interface`. Currently the only defined keyboard interface is `jw::io::ps2_interface`. (I originally planned to use the BIOS interface too, but it doesn't send break codes so it's quite useless)

### Keys
All keys are defined in `<jw/io/key.h>`. To query the current state of a key, you can either use `get(key)` or operator `[]` on the keyboard class. A `key_state` can either be `up`, `down` or `repeat`.  
Keys that don't have a definition in the `key` class can still be used, but they won't have a name or ascii represenation. A `key` is implicitly convertible to an integer number which derives directly from its scan code.  
There are also a number of 'virtual' keys. These don't directly map to a physical key on your keyboard, but are used to keep track of the lock and modifier key states.

### Events
The keyboard offers a `key_changed` event which you can subscribe to. This involves creating a callback of the type `jw::callback<void(jw::io::key_state_pair)>`. To subscribe or unsubscribe, use the `+=` or `-=` operators on the event with your callback function. The event is fired once for each key that changes state, including virtual keys.

### Auto-update mode
By default, you must call the `update()` function on the keyboard periodically to check for changed keys and fire the appropriate events. This is mostly useful when processing I/O at fixed intervals, eg. for each displayed frame.  
The auto-update mode is enabled by calling `auto_update(true)` on the keyboard class. This launches a new thread from the keyboard interface's irq handler whenever new scan codes arrive. You must still call `jw::thread::yield()` periodically to allow this thread to run.

### Using `std::cin`
The `ps2_interface` takes exclusive control over the keyboard, so `std::cin` will no longer receive any characters. To use it again, you must redirect `std::cin` to a streambuf tied to the keyboard class. Calling `keyboard.redirect_cin()` does this for you.  
Note that redirection requires auto-update mode to work, so calling `redirect_cin()` will implicitly enable it.

## Example
```
jw::io::keyboard keyb { std::make_shared<jw::io::ps2_interface>() };

jw::callback<void(jw::io::key_state_pair)> kb_event {[&](auto k) 
{
    if (k.second.is_down())
        std::cout << "You pressed ";
    else
        std::cout << "You released ";
        
    std::cout << k.first.name();
    std::cout << " (ascii: " << k.first.to_ascii(keyb) << ")\n";
}};

keyb.key_changed += kb_event;   // subscribe to the keyboard's event
keyb.auto_update(true);         // automatically launch a thread when new scancodes arrive

while (true) jw::thread::yield();   
```