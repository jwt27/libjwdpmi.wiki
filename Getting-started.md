jwdpmi has it's own `main()` function, as it needs to initialize some things at startup and catch certain exceptions. See `src/main.cpp` if you're curious.

Your program's main function is `int jwdpmi_main(const std::vector<std::string_view>&)`. In order to build, the following compiler flags are required: 

    -std=gnu++2a
    -fconcepts
    -masm=intel
    -fnon-call-exceptions

### Configuration
The configuration file `jwdpmi_config.h` in the root directory allows you to change some compile-time constants. If it doesn't exist:
```sh
$ cp jwdpmi_config_default.h jwdpmi_config.h  
```

### Host compatibility
jwdpmi is mostly tested to work with HDPMI32 and CWSDPMI. It should be compatible with most DPMI hosts, however. If you are compiling with SSE support, HDPMI32 is required in order to run your program.

## Example
```c++
int jwdpmi_main(const std::vector<std::string_view>& args)
{
    std::cout << "Hello, World!\n";
    for (auto&& arg : args)
        std::cout << "Got a command line argument: " << arg << '\n';
    return 0;
}
```