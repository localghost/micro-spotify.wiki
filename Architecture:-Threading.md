# Use cases
* Fire a single, independent piece of code (single task)
* Fire a single task with a single reply executed asynchronously
* Fire a single task and wait for reply (see [Waitable tasks](#waitable-tasks))
* Chain multiple tasks, in specific order (see [Chaining multiple tasks](#chaining-multiple-tasks))

# Waitable tasks
Possible solutions:
* Implement task in terms of std::packaged_task or use std::promise, and return std::future

This might require redesigning `task`/`callable` because result type must be know at the moment of queueing the task but currently it is lost right after `callable` object is created. 

# Chaining multiple tasks
_TBD_

# Things to reconsider

## Queue a task to a not running thread?
Possible solutions for adding tasks to a not running thread:
* Add a task so that it is executed whenever the thread is started
* Change the function's signature to return bool(false) and do not add task to the queue
* Assert (or throw exception) when thread is not running

## How to return result from a task?
_TBD_