# Alarm Manager
* Run or repeat **beyond** the scope of application lifecycle
* Have ability to wake device
* Fire off a `PendingIntent` that will start up a `Service` **in the future**
* Trigger `Service` base on an elapsed interval or a specific clock time
* Android batching alarms with similar interval or times together to preserve battery.
* Alarms are wiped out during device reboot. Needs:
   * Register `RECEIVE_BOOT_COMPLETE` permission
   * Reschedule alarms in BroadcastReceiver
## Applying
### Good
An application needs to perform a local event at exact time or inexact interval. Ex: alarm clock, reminder application
### Not Good
Scheduling network-related tasks
# Job Scheduler
* Background work, especially networking.
* Perform `JobSerivce`
   * Criteria: the device is charging, idle, connected to a network or an unmetered network
   * Other: at a later time
