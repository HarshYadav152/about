## we need a file systems for managing resources in our operating systems.
> here OS file systems comes in handy

## Why a file system?

To organize and protect data, manage storage, and provide a consistent API to users and apps.

**In unix everthing is considered a file wheather it is `Physical device` `Ordinary file`**
- case sesitive `A` not equals to `a`
- Extensions are optional (`ls`, `Makefile`, `README` are valid without `.ext`).
- Hierarchical paths rooted at `/`.
- paths are in `hierarchical structure`

Common file types
- `-` regular file
- `d` directory
- `l` symbolic link
- `c` character device
- `b` block device
- `s` socket
- `p` named pipe (FIFO)

Handy commands
- List with details: `ls -lah`
- Show file type info: `file <path>`
- View mounts: `mount` or `cat /proc/mounts` (Linux)

Permissions model
- Owner, group, others with `rwx` bits; special bits: `suid`, `sgid`, `sticky`.
- Change mode/owner: `chmod`, `chown`.

Paths
- Absolute: starts at `/` (e.g., `/home/leave/sage.mode`)
- Relative: from current directory (e.g., `docs/medical.jutsu`)

---
---