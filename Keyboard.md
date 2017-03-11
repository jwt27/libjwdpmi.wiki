The `jw::io::keyboard` class can be found in `<jw/io/keyboard.h>`. Its constructor takes a `std::shared_ptr` to a `jw::io::keyboard_interface`. Currently the only defined keyboard interface is `jw::io::ps2_interface`. (I originally planned to use the BIOS interface too, but it doesn't send break codes so it's quite useless)

## Example
```
jw::io::keyboard keyb { std::make_shared<jw::io::ps2_interface>() };

jw::callback<void(jw::io::keyboard&, jw::io::key_state_pair)> kb_event {[](auto& kb, auto k) 
{
    if (k.second.is_down())
        std::cout << "You pressed ";
    else
        std::cout << "You released ";
        
    std::cout << k.first.name();
    std::cout << " (ascii: " << k.first.to_ascii(kb) << ")\n";
}};

keyb.key_changed += kb_event;   // subscribe to the keyboard's event
keyb.auto_update(true);         // automatically launch a thread when new scancodes arrive

while (true) thread::yield();   
```