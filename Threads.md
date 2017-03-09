There are two types of threads: Tasks and Coroutines. You can find these in `<jw/thread/task.h>` and `<jw/thread/coroutine.h>`

## Tasks
TODO
### Example
```
jw::thread::task<void(std::string)> my_task { [](auto msg)
{
    for (auto c : hello)
    {
        std::cout << c;
        jw::thread::yield();
    }
    std::cout << std::endl;
} };

my_task->start("Hello, World!");

// do_other_stuff_here();

my_task->await();
```

## Coroutines
TODO
### Example
```
jw::thread::coroutine<char()> my_coroutine { [](auto& self)
{
    std::string hello { "Hello, World!" };
    for (auto c : hello)
        self.yield(c);
} };

my_coroutine->start();

while (my_coroutine->try_await())
{
    std::cout << my_coroutine->await();
}
```

## Exceptions
TODO