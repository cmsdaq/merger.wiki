# Merger Wiki

Welcome to the merger wiki!

### Feature/Update Wish List
  * Add support for monitoring of the total number of threads spawned
  * Add support for treating and/or logging theorized Lustre issues/hiccups
    * Measure the time required by the various Lustre I/O operations. Log them if they take too long
    * Date and time of the update
  * Factor out the parsing of JSON filenames and files into a separate module
  * Make sure the lock-file handling is thread safe
  * Try to use Lustre Changelogs instead of polling to discover files on Lustre
