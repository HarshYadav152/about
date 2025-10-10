## anything that is execute with its own resources and state is called a process.

> many types of process some of them is listed below.
- `process 0`
    - first process invoke when the os boot (`also called bootstrap process`)
- `process 1`
    - init process which initiate the kernel mode or user mode as per the requirements.

Key attributes
- PID, PPID, UID/GID, priority, nice value
- State: new, ready, running, waiting/blocked, stopped, zombie, terminated
- Open file descriptors, signal handlers

Address space (typical)
- Text (code), data, BSS, heap, stack, and mapped regions (shared libs).

Special processes
- Process 0: scheduler/swapper (kernel)
- Process 1: `init`/`systemd` — ancestor of user-space services

Lifecycle and model
- Create: `fork()` duplicates the process; `exec()` overlays a new program
- Wait/exit: `wait()`/`waitpid()`, `_exit()`
- Scheduling and context switches managed by the kernel

Related
- Threads share an address space within a process.
- IPC: pipes, sockets, shared memory, message queues.

### it contains many items like
1. Interface communication.
2. Memory Management.
3. Schedular.
4. Process Address Space.