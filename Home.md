# Merger Wiki

Welcome to the merger wiki!

### Feature/Update Wish List
  * Add support for monitoring of the total number of threads spawned
  * Add support for treating and/or logging theorized Lustre issues/hiccups
    * Measure the time required by the various Lustre I/O operations. Log them if they take too long.
    * Name of the BU holding the lock
    * Date and time of the update
  * Remove duplicated time stamps from the logs
  * Factor out the parsing of JSON filenames and files into a separate module
  * Make sure the lock-file handling is thread safe
  * Set up a centralized logging servier
  * Use messages instead of files to notify the transfer hook about new work
  * Try to use Lustre Changelogs instead of polling to discover files on Lustre
