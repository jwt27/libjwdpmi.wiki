jwdpmi needs to do some things on startup, so it overrides the `main()` function. (currently it doesn't do much but I have some things planned)

Your program's main function is `int jwdpmi_main(std::deque<std::string>)`.

### Configuration
The configuration file `jwdpmi_config.h` in the root directory allows you to change some compile-time constants. If it doesn't exist:
```
$ cp jwdpmi_config_default.h jwdpmi_config.h  
```

## Example
```
int jwdpmi_main(std::deque<std::string> args)
{
    std::cout << "Hello, World!\n";
    for (auto& arg : args)
        std::cout << "Got a command line argument: " << arg << '\n';
    return 0;
}
```