## What is an inode?

## like storing data regarding each file and associate it with each file created.
A per-file metadata record used by Unix-like file systems (e.g., ext4, UFS, XFS).

> table on the disc for each file
### contains the details about the files including these.
- Ownership: UID, GID
- Permissions and type: mode bits
- Size (bytes)
- Link count (hard links)
- Timestamps: atime, mtime, ctime
- Data block pointers: direct, single-, double-, triple-indirect
- Flags and ACLs (FS-dependent)

Notes
- Filenames live in directories mapping names → inode numbers.
- Hard links share the same inode; symlinks are separate inodes pointing to a path.
- Running out of inodes prevents new file creation even if space remains.