# Use cases
* Fire a single, independent piece of code (single task)
* Fire a single task with a single reply executed asynchronously
* Fire a single task and wait for reply (see [Waitable tasks](#waitable-tasks))
* Chain multiple tasks, in specific order (see [Chaining multiple tasks](#chaining-multiple-tasks))
* Fire a timed task (see [Timed tasks](#timed-tasks))
* Cancel a task (see [Cancellable tasks](#cancellable-tasks))

# Waitable tasks
Possible solutions:

* Implement task in terms of `std::packaged_task` or use `std::promise`, and return `std::future`

 This might entail redesign of the `task`/`callable` because result type must be known at the moment of queueing the task but currently it is lost right after `callable` object is created. On the other hand, if this is only to provide the wait feature, the result type might be always set to `void`, the bigger issue is that the user would be paying for something she does not use.

* Use `std::condition_variable` internally

# Cancellable tasks
See
* [MSDN](http://msdn.microsoft.com/en-us/library/vstudio/system.threading.tasks.task(v=vs.110).aspx)
* [TBB](https://software.intel.com/en-us/node/506306)

## Task handle
~~Add a method that would return a copyable handle to a task through which the task could be cancelled (and more?). It should probably store a sort of a weak reference to the task so that it would not sustain the life of a task and which would know (thread-safely) whether or not task object has been destroyed or not.~~

Task and task handle should have reference to common task state which should store information such as: whether task cancellation was requested or the task has started, etc.

## `cancel()` returning `bool`

It might be convenient if the `cancel()` method returned information whether cancellation succeeded.

Main **disadvantage** is that it may make task internals more complex.

See [task status](#task-status).

## task status

Task's shared state should contain information about task's current status, i.e. whether it was started, cancelled, finished and so on. This should be an atomic and it should be updated using `compare_and_exchange_strong()` API. This should solve the problem with returning whether task was successfully canceled or not from the `cancel()` API.

# Chaining multiple tasks
_TBD_

# Timed tasks
Tasks that should be executed no sooner than specified amount of time units
* Use [`std::priority_queue<>`](http://www.cplusplus.com/reference/queue/priority_queue/) adaptor to store timed events

 **Issue #21** `std::priority_queue` does not work well with movable types; will probably have to build a custom priority queue using `std::vector` and `std::{make|pop|push}_heap` algorithms [[

Q&A:
* Should all events go via priority_queue or a there should be two queues one for timed and one for regular events? Would such approach be faster?

 Regular queue could be lock-free but I don't think that priority_queue could be. However, probably some synchronization will be required any-way, either in the queue itself or on some higher level.

# Things to reconsider

## Queue a task to a not running thread?
Possible solutions for adding tasks to a not running thread:
* Add a task so that it is executed whenever the thread is started
* Change the function's signature to return bool(false) and do not add task to the queue
* Assert when thread is not running _(current approach)_
* Throw exception if thread is not running

## How to return result from a task?

This would have to be done via a `std::future` like component. However, such type would have to be templated on the result type and as such would be impossible to store in `message_loop` unless it would also be a template. But, following Microsoft approach, there could be two classes: a regular one `task` and a template class `task<>` with the latter inheriting from the former.