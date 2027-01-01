# Week 9 – Container Technology
## Quick Exam Review

### 1. Virtual Machines vs Containers
- VM = Virtual hardware + Guest OS
- Hypervisor = Manages virtual machines
- VM = Own kernel
- Container = Shares host kernel
- VM = Heavy, slower startup
- Container = Lightweight, faster startup

### 2. Namespaces
- Namespaces = Isolation (العزل)
- PID = Process IDs
- NET = Network interfaces
- MNT = Mount points / Filesystem
- UTS = Hostname & domain name
- UTS = UNIX Time-Sharing
- IPC = Inter-process communication
- USER = User & group IDs
- CGROUP = Cgroup visibility

### 3. Cgroups
- Cgroups = Resource limits (تحديد الموارد)
- CPU = CPU usage
- Memory = RAM usage
- I/O = Disk read/write usage
- PIDs = Number of processes
- CPU shares = Relative priority
- CPU quota = Maximum CPU limit
- OOM = Out of Memory

### Important Numbers
- 1 CPU = 1 billion NanoCPUs
- 512 MiB = 536,870,912 bytes

### 4. OverlayFS ⭐ IMPORTANT
- OverlayFS = Layered filesystem
- LowerDir = Read-only image layers
- UpperDir = Writable container layer
- MergedDir = Combined filesystem view
- WorkDir = Internal working directory

### Copy-on-Write (CoW)
- CoW = Copy before modification
- Step 1 = Copy LowerDir → UpperDir
- Step 2 = Modify the copy
- Original image = Unchanged
- Delete lower file = Whiteout

### 5. Container Storage
- Image = Read-only template
- Container = Running instance of an image
- Immutable = Cannot be changed
- Writable layer = Container-specific changes
- Shared layers = Multiple containers share image layers
- Volume = Persistent data storage
- Bind mount = Host file/directory mounted into container
- Remove container = Writable layer deleted
- Named volume = Data survives container removal

### 6. Main Keywords to Memorize ⭐
- Namespaces = Isolation
- Cgroups = Resource limits
- Namespaces = What a process can see
- Cgroups = How much a process can use
- OverlayFS = Layered filesystem
- CoW = Copy before modification
- LowerDir = Read-only
- UpperDir = Writable
- MergedDir = Combined view
- Volume = Persistence
- Image = Immutable
- VM = Hardware virtualization
- Container = OS-level virtualization
