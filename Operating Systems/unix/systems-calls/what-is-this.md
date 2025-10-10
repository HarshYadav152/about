## Ask for a work or task from `kernel`

Common categories and examples

1. Information Maintenance
    - eg. `getpid()`, `gettimeofday()`, `uname()`
2. Device Management
    - eg. `ioctl()`, `mmap()`, `fsync()`
3. Proces Control
    - eg. `fork()`, `execve()`, `waitpid()`, `_exit()`, `kill()`
4. File Management
    - eg. `open()`, `close()`, `read()`, `write()`, `lseek()`, `stat()`
5. Communication
    - eg. `pipe()`, `socket()`, `bind()`, `connect()`, `send()`, `recv()`, `shmget()`

Notes
- User space can’t access hardware directly; it enters the kernel via system calls.
- Errors are reported via `-1` and `errno`.