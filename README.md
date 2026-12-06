# Ultimate Linux Guide

A practical collection of Linux revision notes covering fundamentals, system administration, networking, storage, and day-to-day command-line usage.

## Topics

| Section | Topics covered |
| --- | --- |
| [Getting Started](./01-getting-started/) | Linux fundamentals, distributions, system components, setup, and package managers |
| [Folder Structure](./02-folder-structure/) | Important directories and the Linux filesystem hierarchy |
| [User Management](./03-user-management/) | Users, passwords, groups, sudo access, and privilege escalation |
| [File Management](./04-file-management/) | Navigating, creating, copying, moving, viewing, and deleting files |
| [VI Editor](./05-vi-shortcuts/) | Essential modes and shortcuts for editing with Vi |
| [File Permissions](./06-file-permissions/) | Read, write, execute permissions and ownership |
| [Process Management](./07-process-management/) | Viewing and controlling running processes |
| [Monitoring](./08-monitoring/) | CPU, memory, disk, and system performance |
| [Networking](./09-networking/) | Basic Linux networking concepts and commands |
| [Disk Management](./10-disk-management/) | Filesystems, partitions, mounts, and storage |

## Getting Started

No Linux installation is required to begin reading the notes. For hands-on practice, Docker provides a lightweight Linux environment on Windows, macOS, or Linux:

```bash
docker run -dit \
  --name ubuntu-container \
  --hostname ubuntu-dev \
  --cpus="2" \
  --memory="4g" \
  ubuntu:latest /bin/bash

docker exec -it ubuntu-container bash
```

To stop and remove the practice container:

```bash
docker stop ubuntu-container
docker rm ubuntu-container
```

## Repository Guide

Start with [Linux fundamentals](./01-getting-started/01-fundamentals.md), then continue through the numbered sections in order. Commands should be tested in a disposable virtual machine or container before being run on a production system.

## Contributing

Contributions are welcome. When adding or correcting a topic:

1. Keep notes clear and beginner-friendly.
2. Place content in the relevant numbered section.
3. Use fenced code blocks for commands.
4. Verify commands and examples before submitting them.

## License

This repository does not currently declare a license.
