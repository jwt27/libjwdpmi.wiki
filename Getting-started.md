libjwdpmi needs to do some things on startup, so it overrides the `main()` function. (currently it doesn't do much but I have some things planned)

Your program's main function is `jwdpmi_main(std::deque<std::string>)`.