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
Task and task handle should have reference to common task state which should store information such as: whether task cancellation was requested or the task has started, etc.

## `cancel()` returning `bool`

It might be convenient if the `cancel()` method returned information whether cancellation succeeded.

Main **disadvantage** is that it may make task internals more complex.

See [task status](#task-status).

## task status

Task's shared state should contain information about task's current status, i.e. whether it was started, cancelled, finished and so on. This should be an atomic and it should be updated using `compare_and_exchange_strong()` API. This should solve the problem with returning whether task was successfully canceled or not from the `cancel()` API.

## cancellation token

All the related tasks share a cancellation token which on cancel should stop all the not yet executed tasks from being executed and synchronise with the already running tasks.
The easiest way would be to pass to cancellation token the task object and on cancel acquire handle for that task and try to cancel or wait for it via a handle. But, what if client already acquire the handle? Should it be assumed that client either uses the handle explicitly or uses cancellation token, i.e. he can't use both features at the same time? 

### Questions

* What about tasks spawned by already running tasks?
  * They should inherit the cancellation token of the parent task, but how to implement this.

# Chaining multiple tasks

* Use task continuation, preferably by adding `then()` API to the `task` class or `task_handle` class (which one is better?)

## Possible approaches:
* `then()` returns task object

  In such case `task` should be re-written so that it is only a proxy API to the internal task state (not   shared state) stored as a pointer (probably via `std::shared_ptr`).

* `then()` returns reference to the continuation task stored inside

  Add component (not a template!) that would be able to store the task and on setting the task it would return reference to the task object. But what if someone moves that task out of the continuation object?

* `then()` returns pointer to the task

  To keep the API consistent tasks should be passed via pointers (exactly what I did not wanted).

* `then()` is `task_handle` API

  Somehow less convenient. Might require additional synchronisation. Continuations could be set after the task has completed so (probably) `task_handle` should be responsible for posting the continuation to the message loop but that gives rise to a set of new problems, e.g. which message loop? `task_handle` would have to be coupled with `message_loop`, etc.

## Things to re-consider:
* What if user passes task and its continuation manually to different threads?

# Timed tasks
Tasks that should be executed no sooner than specified amount of time units
* Use [`std::priority_queue<>`](http://www.cplusplus.com/reference/queue/priority_queue/) adaptor to store timed events

 **Issue #21** `std::priority_queue` does not work well with movable types; will probably have to build a custom priority queue using `std::vector` and `std::{make|pop|push}_heap` algorithms.

Q&A:
* Should all events go via priority_queue or a there should be two queues one for timed and one for regular events? Would such approach be faster?

 Regular queue could be lock-free but I don't think that priority_queue could be. However, probably some synchronization will be required any-way, either in the queue itself or on some higher level.

# Things to reconsider

<del>## How to return result from a task?</del>

<del>This would have to be done via a `std::future` like component. However, such type would have to be templated on the result type and as such would be impossible to store in `message_loop` unless it would also be a template. But, following Microsoft approach, there could be two classes: a regular one `task` and a template class `task<>` with the latter inheriting from the former.</del>

## Cancelled tasks sustain shared state

To throw `cancelled` exception, shared state has to be valid each time user calls `get()` on a task handle. But this would prolong the life of the shared state which, in normal case, is removed after the first call to `get()`. What should/can be done with this?

To introduce this swap (in `base::task_handle`) registration of deleting the shared state with throwing cancelled exception.

**Currently, cancelled exception is thrown only at first call to `base::task_handle::get()`. All consecutive calls result in no state exception.**

## Task scheduler

Many of the API calls could be done asynchronously on any thread which should improve responsiveness of some components. This could be achieved with a task scheduler that would spread tasks on a pool of worker threads.

## Single-threaded tasks

Some tasks are created, executed and cancelled on the same thread. For such tasks, there is no need for synchronisation. Removing it could improve performance.