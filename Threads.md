There are two types of threads: Tasks and Coroutines. You can find these in `<jw/thread/task.h>` and `<jw/thread/coroutine.h>`

## Tasks
TODO
### Example
```
jw::thread::task my_task { [](auto msg)
{
    for (auto c : msg)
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
auto my_coroutine = jw::thread::make_coroutine<char> { []()
{
    using namespace jw::thread;
    std::string hello { "Hello, World!" };
    for (auto c : hello)
        coroutine_yield<char>(c);
} };

my_coroutine->start();

while (my_coroutine->try_await())
{
    std::cout << my_coroutine->await();
}
```

## Exceptions
When an uncaught exception occurs on a thread, it will be thrown from the first call to either `try_await()`, `await()`, or `abort(true)`. Exceptions are thrown in a `std::nested_exception`, together with a `jw::thread::thread_exception` to identify the throwing thread. You must call `std::rethrow_if_nested(e)` recursively to find the original exception.

### Orphaned threads
When you lose the `task` or `coroutine` object pointing to a thread, it is considered orphaned. By default, this will throw an `jw::thread::orphaned_thread` exception on the thread, in an attempt to abort it. To allow orphaning, set the flag `task->allow_orphan = true;`.  
With no way to call `await()`, it is impossible to catch exceptions from an orphaned thread. When an uncaught exception does occur, it will be rethrown on the parent thread, without warning! This should be avoided, obviously.