# Requirements
Data is synchronized by two ways:
* Application to Server
* Server to application
## Application to Server
They are realtime data:
* Route progress
* Driver/Bus/Student actions, for example: driver log in/ log out, bus start run/end run, student on board/disembark,...
## Server to application
They are cached data:
* Driver authentication
* Selected route info
* New route info
# Expectation
* A http request module to get or send data to server (ex: using Retrofit). They have 2 parts:
   * Implementation
   * Interface for other service to communicate
* A service to synchronize data get from or send data to above http request module. It can be a:
   * SyncAdapter for Cached Data
   * Handler for realtime data
