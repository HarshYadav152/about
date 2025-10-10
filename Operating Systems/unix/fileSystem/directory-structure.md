```bash
/
├─ bin    -> essential user binaries
├─ sbin   -> essential system binaries (root)
├─ etc    -> system-wide config
├─ lib    -> core shared libraries
├─ usr    -> userland apps, libs, headers
│  ├─ bin
│  ├─ sbin
│  └─ local
├─ var    -> variable data (logs, spool, cache)
├─ tmp    -> temporary files
├─ home   -> user home directories
│  ├─ user1
│  └─ user2
├─ opt    -> optional/add-on packages
├─ dev    -> device nodes
└─ proc   -> process/kernel pseudo-FS (Linux)
```
> /home/user1/file.hello

### Types of pathname
1. Absolute pathname `/home/user1/file.hello`
2. Relative pathname `file.hello`

see also about [inode](what-is-inode.md)
---
---