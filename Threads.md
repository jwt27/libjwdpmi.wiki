There are two types of threads: Tasks and Coroutines. You can find these in `<jw/thread/task.h>` and `<jw/thread/coroutine.h>`

## Tasks
### Example


## Coroutines
### Example
```
thread::coroutine<char()> my_coroutine { [](auto& self)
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