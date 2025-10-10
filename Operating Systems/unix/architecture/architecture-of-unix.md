## Layered Architecture (`for a reason --> by design`)

> Hardware + Kernel + Systems Calls + Interface(shell) + application utilities.

User space
- Shells, commands, apps, libraries (libc)

System call interface (SCI)
- Boundary between user space and kernel space

Kernel space
- Process scheduler, virtual memory, VFS (virtual file system), device drivers, IPC

Hardware
- CPU, memory, devices

### user -> shell -> kernel -> hardware

Notes
- Monolithic kernel with modular drivers (loadable kernel modules).
- Everything-is-a-file via VFS: uniform APIs for many file systems and devices.
- File descriptors identify open files, sockets, pipes.