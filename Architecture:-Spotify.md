# Processing events

~~The `sp_session_process_events()` function MUST be called from `notify_main_thread` callback or after a timeout the function has returned. If it gets called from inside the callback the timer should be reset to the new value.~~

~~Requires a kind of a timer component.~~