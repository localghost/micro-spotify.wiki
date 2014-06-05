##### Adding task to a not running message loop
What should happen if a task is added to a not running message loop?
* Assertion should be raised
* Exception should be thrown
* The task should be ignored silently
* The task should be added and executed according to the schedule _(current approach)_