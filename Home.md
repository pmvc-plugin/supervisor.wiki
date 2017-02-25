## Concept
   * https://github.com/brianlmoon/Supervisor
   * https://github.com/walkor/Workerman

## posix function
   * http://php.net/manual/en/ref.posix.php
   * posix_kill
   * posix_setsid
   * posix_getpid

## pcntl function
   * http://php.net/manual/en/ref.pcntl.php
   * pcntl_fork
   * pcntl_signal
   * pcntl_signal_dispatch
   * pcntl_wait
   * pcntl_wexitstatus

## PCNTL Predefined Constants
   * http://php.net/manual/en/pcntl.constants.php

## Linux Kill(2)
   * http://man7.org/linux/man-pages/man2/kill.2.html
```
       If sig is 0, then no signal is sent, but existence and permission
       checks are still performed; this can be used to check for the
       existence of a process ID or process group ID that the caller is
       permitted to signal.
```