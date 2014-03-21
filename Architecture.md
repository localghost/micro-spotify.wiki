# Threading
* Main (UI)
* Audio
* Networking (libspotify) - multiple?

# Components
* UI (platform specific)
* Configuration
 * Parser (use INI format and boost property tree library)
* Search engine
* Audio system (audio playing subsystem will be platform specific)

# Classes
* Session
* Configuration
 * ConfigurationItem (observable)
* Search
* SearchQuery
* MainLoop (platform specific; used to register sp_session_process_events)