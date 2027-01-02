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



# Week 10 – Docker Images & Dockerfiles
## Quick Exam Review

### 1. Image vs Container
- Image = Read-only template
- Container = Runtime instance of an image
- Dockerfile = Instructions to build an image

### 2. Tags vs Digests
- Tag = Mutable reference
- Digest = Immutable content identifier
- latest = Does NOT guarantee newest version
- Digest = Stronger reproducibility

### 3. Dockerfile Instructions ⭐
- FROM = Base image
- RUN = Executes during build
- COPY = Copies files into image
- CMD = Default runtime command
- ENTRYPOINT = Main executable
- WORKDIR = Working directory
- ARG = Build-time variable
- ENV = Build + runtime variable
- EXPOSE = Documents container port
- USER = Sets execution user

### 4. Image Layers
- RUN = Creates filesystem layer
- COPY = Creates filesystem layer
- ENV, CMD, EXPOSE = Metadata
- Shared layers = Less storage

### 5. Build Cache ⭐
- Cache = Reuse unchanged build steps
- Changed step = Invalidates following steps
- Dependencies first = Better caching
- Application code = Copy after dependencies

### 6. Multi-Stage Build
- Multi-stage = Multiple build stages
- Build stage = Compiles application
- Runtime stage = Runs application
- Multi-stage = Smaller final image
- Multi-stage = Fewer unnecessary tools

### 7. Port Mapping ⭐
- -p = Publish port
- Format = -p HOST_PORT:CONTAINER_PORT
- Example = -p 8080:3000
- Host port = 8080
- Container port = 3000
- EXPOSE = Documentation only
- EXPOSE ≠ Port publishing

### 8. Other Important Concepts
- .dockerignore = Excludes build context files
- Non-root USER = Reduced privileges
- docker save = Save image
- docker load = Restore image
- docker export = Export container filesystem
- docker import = Create image from filesystem
- docker history = Image build history

### 9. Main Keywords to Memorize ⭐
- Image = Template
- Container = Running instance
- Dockerfile = Build instructions
- Tag = Mutable
- Digest = Immutable
- FROM = Base image
- RUN = Build time
- CMD = Runtime default
- ENTRYPOINT = Main executable
- COPY = Copy files
- WORKDIR = Working directory
- ARG = Build only
- ENV = Build + runtime
- EXPOSE = Documentation
- USER = Execution user
- Cache = Reuse build steps
- Multi-stage = Smaller image
- -p = Port publishing
- .dockerignore = Exclude files
