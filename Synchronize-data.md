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
* Selected route info
* New route info
# Expectation
* A **sample** http request module to get or send data to server. It's used for **testing** sync data service. It has 2 parts:
   * Implementation
   * Interface for other service to communicate
* A service to synchronize data get from or send data to http request module
## Application to Server
It can be a Handler for realtime data
## Server to Application
It can be a SyncAdapter for Cached Data
