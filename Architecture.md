# Threading
* Main (UI)
* Audio
* Networking (libspotify) - multiple?

## Q&A

* Should each thread contain a private message loop?  
 TBD
* Should session management be on a separate thread?  
 TBD
* Are session callbacks run on a main thread (in particular, are they run on the thread they were registered at)?  
 needs checking

# Components
* UI (platform specific)
* Configuration
 * Parser (use INI format and boost property tree library)
* Search engine
 * Search
 * SearchQuery
* Audio system (audio playing subsystem will be platform specific)
* MainLoop (platform specific; used to register sp_session_process_events)
* Session (split it into sub-interfaces? hardly possible!)

# Things to reconsider

## Configuration

### load/save
Currently configuration management is not very flexible. Load/save API is coupled with what properties configuration object stores. Thus, if a second configuration object would be needed it would need to contain its own load/save API crafted specifically for it needs. In that case it would be a good idea to decouple load/save API from a configuration object. This, however, would require for the configuration object to be a mapping container (simple solution) or it would have to provide serializing/deserializing API. The actual loading/saving could be done by a separate entity - Configuration Manager.

### external updates
Configuration Manager could additionally watch for external changes in the configuration file (edited by user via an external editor) and either trigger configuration update in run-time or if necessary forward notification to the user with suggestion to restart the application.

### life expectancy
This component should outlive all others.

## Session

### Music delivery
Preallocate some memory for buffering

1. Allocate a buffer (pool?) for delivered frames
1. music_delivery fills a buffer if it is unused (up to the size of the buffer), if not 0 is returned so that libspotify resends the frames
1. music_delivery calls on_frame_delivered (on engine thread)
1. on_frame_delivered launches all the signals
1. on_frame_delivered marks the buffer as unused

## Base

### Message loop
Should _active__ flag be set not only via a task but explicitly in the _stop()_ method as well?

**Pros**
* If there are many tasks in the queue loop would have to execute all of them before processing the one that sets the _active__ flag but this way loop can finish on the next iteration (but is it a good approach?)

**Cons**
* It has to be atomic

If it is decided that _active__ should be set in _stop()_ as well then queue would have to be cleared so that on next call to _start()_, though not a common use case, old tasks are not restored (don't I want that?). This would have to be done probably in the _start()_ method since it can't be done in _stop()_ (since quit task is queued there).

### Thread

#### Use cases
* Fire a single, independent piece of code (single task)
* Fire a single task with a single reply
* Fire a single task and wait for reply (see Waitable tasks)
* Chain multiple tasks, in specific order (see Chaining multiple tasks)

#### Queue a task to a not running thread?
Possible solutions for adding tasks to a not running thread:
* Add a task so that it is executed whenever the thread is started
* Change the function's signature to return bool(false) and do not add task to the queue
* Assert (or throw exception) when thread is not running

#### Waitable tasks
Possible solutions:
* Implement task in terms of std::packaged_task or use std::promise, and return std::future

#### Chaining multiple tasks
// TBD