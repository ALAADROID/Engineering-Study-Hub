# System Programming — Final Exam Notes

# Week 9 — Container Technology

## 1. Containers vs. Virtual Machines (VMs)

- Containers share the host Linux kernel.
- VMs have their own operating system and kernel.
- Containers are lighter and faster than VMs.
- Containers are isolated from each other.

## 2. Linux Namespaces

**Namespaces = What can a process see?**

Namespaces provide isolation, NOT resource limits.

| Namespace | What it isolates |
|-----------|------------------|
| PID | Process IDs |
| NET | Network interfaces, IPs, routing |
| MNT | Filesystem mounts |
| UTS | Hostname and domain name |
| USER | User IDs and Group IDs |
| IPC | Inter-process communication |
| CGROUP | Visibility of cgroup hierarchy |
| TIME | System clock offsets |

### Important Concepts

- PID 1: Responsible for signal handling and reaping zombie processes.
- `--init`: Uses a lightweight init process.
- veth pairs: Connect container networking to the Docker bridge.
- USER namespace: Can map container root to a different host UID.
- Container root does not necessarily mean host root.

## 3. cgroups (Control Groups)

**cgroups = How much resource can a process use?**

They control resource consumption:
- CPU
- Memory
- Other system resources

### CPU

- CPU Shares: Relative priority when CPU resources are competing.
- CPU Quota: Maximum CPU usage allowed.

| Flag | Meaning |
|------|---------|
| `--cpu-shares` | Relative CPU weight |
| `--cpus` | CPU usage limit |
| `--memory` | RAM limit |

### Important Conversions

- 1 CPU = 1,000,000,000 NanoCPUs
- 0.5 CPU = 500,000,000 NanoCPUs
- 1 MB (MiB) = 1,048,576 bytes
- 512 MiB = 536,870,912 bytes

### OOM (Out of Memory)

When a container exceeds its memory limit, the kernel may terminate its processes.

- OOMKilled = true → Process was killed due to memory exhaustion.

### cgroups v2 Files

- `memory.max` → Maximum memory limit
- `memory.current` → Current memory usage
- `cpu.max` → CPU bandwidth limit

### cgroups Version

- `cgroup2fs` → Version 2
- `tmpfs` → Version 1 (worksheet environment check)

---

## 4. Layered Filesystem & OverlayFS ⭐

**Important exam topic!**

Docker images consist of multiple read-only layers.

OverlayFS combines these layers into one filesystem view.

### Three Main Components

- **LowerDir:** Read-only image layers.
- **UpperDir:** Writable container layer.
- **MergedDir:** Combined filesystem view.

```text
       Container
           |
       MergedDir
      /         \
 UpperDir      LowerDir
 Writable      Read-only
```

### Copy-on-Write (CoW)

When a container modifies an existing image file:

1. The original file exists in LowerDir.
2. Docker copies it to UpperDir (copy-up).
3. The modification happens in UpperDir.
4. The original image remains unchanged.

### Important Rules

- Images are immutable (read-only).
- Each container has its own writable layer.
- Multiple containers can share the same image.
- Changes in one container do not affect other containers.
- Shared layers reduce storage usage.
- Copy-up happens when an existing lower-layer file needs modification.

### Writable Layer vs. Volume

| Feature | Writable Layer | Volume |
|---------|----------------|--------|
| Container stopped | Data remains | Data remains |
| Container removed | Data lost | Data remains |
| Persistent storage | No | Yes |
| Independent of container | No | Yes |

- Volumes and bind mounts provide persistent storage.
- Removing a container does not automatically remove its named volumes.

---

## 5. Docker on Different Operating Systems

- Linux: Uses the native Linux kernel.
- Windows: Linux containers use WSL 2 or a Linux VM.
- macOS: Linux containers run inside a lightweight Linux VM.

Linux containers require a Linux kernel.

## 6. Important Commands

```bash
docker --version
docker info
uname -r

ls /proc/self/ns/
grep overlay /proc/filesystems

docker inspect container_name
docker exec container_name ps aux

docker run --rm --init alpine ps aux
docker run --rm --user 1000:1000 alpine id

docker run -d --cpus="0.5" nginx:alpine
docker run -d --memory="512m" nginx:alpine

docker volume ls
```

## 7. Quick Revision

- Namespaces → Visibility and isolation.
- cgroups → Resource limits.
- OverlayFS → Layered filesystem.
- CoW → Copy before modifying.
- LowerDir → Read-only.
- UpperDir → Writable.
- MergedDir → Combined view.
- Volume → Persistent data.
- Container → Shares host kernel.

---

# Week 10 — Container Images, Dockerfiles & Containerizing Applications

## 1. Image vs. Container

- Image: Read-only template.
- Container: Runtime instance of an image.
- One image can create multiple containers.
- Each container has its own writable layer.
- Container changes do not modify the original image.

## 2. Image Layers

- Images contain read-only filesystem layers.
- Layers can be shared between images.
- Layer sharing reduces storage and download time.
- Not every Dockerfile instruction creates a filesystem layer.

```bash
docker history nginx:1.27-alpine
docker inspect nginx:1.27-alpine --format='{{len .RootFS.Layers}}'
docker diff container_name
```

`docker diff` shows filesystem changes in a container.

## 3. Image Naming

Example:

`docker.io/library/nginx:1.27-alpine`

- Registry: docker.io
- Namespace: library
- Repository: nginx
- Tag: 1.27-alpine

### Tags vs. Digests

- Tag: Mutable image reference.
- Digest: Content-based cryptographic identifier.
- Digest provides stronger reproducibility.
- `latest` does NOT guarantee the newest image.
- Publishers can reassign tags.

### Semantic Versioning (SemVer)

Format: MAJOR.MINOR.PATCH

Example: 2.4.1

- Major = 2 → Breaking changes.
- Minor = 4 → New backward-compatible features.
- Patch = 1 → Backward-compatible fixes.

### Registries

- Docker Hub
- Amazon ECR
- Google Artifact Registry
- GitHub Container Registry (GHCR)
- Harbor

A registry stores and distributes images.

```bash
docker login
docker pull image_name
docker push image_name
docker tag source_image target_image
```

---

## 4. Dockerfile Instructions ⭐

A Dockerfile is a blueprint for building an image.

| Instruction | Purpose |
|-------------|---------|
| FROM | Select base image |
| WORKDIR | Set working directory |
| COPY | Copy files into image |
| RUN | Execute command during build |
| CMD | Default container command |
| ENTRYPOINT | Main container executable |
| ENV | Set environment variable |
| ARG | Build-time variable |
| EXPOSE | Document container port |
| USER | Set execution user |
| LABEL | Add image metadata |

### Filesystem Layers

| Instruction | Creates filesystem changes? |
|-------------|-----------------------------|
| FROM | Uses base image layers |
| WORKDIR | May create directory |
| COPY | Yes |
| RUN | Yes |
| ENV | No |
| EXPOSE | No |
| CMD | No |
| ENTRYPOINT | No |
| USER | No |
| LABEL | No |
| ARG | No |

Metadata instructions can appear in image history without creating filesystem layers.

### RUN vs. CMD vs. ENTRYPOINT

- RUN → Executes during image build.
- CMD → Default command when container starts.
- ENTRYPOINT → Main executable when container starts.

Example:

```dockerfile
FROM alpine:3.20
WORKDIR /app
COPY testfile.txt .
RUN apk add --no-cache curl
ENV APP_ENV=production
EXPOSE 8080
CMD ["cat", "/app/testfile.txt"]
```

---

## 5. Build Cache ⭐

Docker reuses previous build results when possible.

- Unchanged steps can use cache.
- Changing a step can invalidate subsequent steps.
- Frequently changed files should be copied later.
- Dependencies should be installed before copying application code.

### Good Order

```dockerfile
COPY package*.json ./
RUN npm install
COPY . .
```

If only application code changes:
- Dependency installation can use cache.
- Application files are copied again.

If package files change:
- Dependency installation is rebuilt.
- Subsequent steps may be rebuilt.

---

## 6. ARG vs. ENV ⭐

| Feature | ARG | ENV |
|---------|-----|-----|
| Build time | Yes | Yes |
| Runtime | No | Yes |
| Stored as runtime environment variable | No | Yes |

Example:

```dockerfile
ARG BUILD_NOTE=default
ENV APP_ENV=production
RUN echo "$BUILD_NOTE"
```

```bash
docker build --build-arg BUILD_NOTE=custom -t test:1.0 .
```

- BUILD_NOTE is available during build.
- APP_ENV is available during build and runtime.
- Do not use ARG for secrets.
- Use BuildKit secret mounts for build secrets.

---

## 7. Multi-Stage Builds ⭐

Purpose:
- Separate build-time and runtime dependencies.
- Reduce final image size.
- Exclude unnecessary build tools.
- Reduce attack surface.

Example:

```dockerfile
FROM golang:1.23-alpine AS builder
WORKDIR /src
COPY main.go .
RUN go build -o /out/app main.go

FROM alpine:3.20
COPY --from=builder /out/app /app
CMD ["/app"]
```

- Builder stage compiles the application.
- Runtime stage contains the required output.
- Build tools are not automatically included in the final image.

---

## 8. Build Context & .dockerignore

Build context = Files available to Docker during the build.

```bash
docker build -t myapp:1.0 .
```

The dot (`.`) means the current directory is the build context.

`.dockerignore` excludes unnecessary files from the build context.

Example:

```text
.git
node_modules
*.log
.env
coverage
```

Benefits:
- Smaller build context.
- Faster builds.
- Avoids accidentally copying unnecessary files.

---

## 9. Non-Root User

Running applications as non-root reduces privileges.

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY --chown=node:node . .
USER node
CMD ["node", "app.js"]
```

- USER selects the runtime user.
- `--chown` sets file ownership.
- Default root execution is less desirable.

---

## 10. Port Mapping ⭐

Format:

`-p HOST_PORT:CONTAINER_PORT`

Example:

```bash
docker run -d -p 8080:3000 myapp:1.0
```

- Host port = 8080
- Container port = 3000
- Access: http://localhost:8080

Important:
- EXPOSE only documents the port.
- EXPOSE does NOT publish the port.
- `-p` publishes the port.
- Application must listen on the correct container port.

---

## 11. Save vs. Export

| Command | Purpose |
|---------|---------|
| `docker save` | Save image with layers and metadata |
| `docker load` | Restore saved image |
| `docker export` | Export container filesystem |
| `docker import` | Create image from filesystem archive |

```bash
docker save -o image.tar myapp:1.0
docker load -i image.tar
```

- Save preserves image layers and tags.
- Export does not preserve the original image history.

---

## 12. Image & Container Lifecycle

```bash
docker build -t myapp:1.0 .
docker images
docker run -d --name app myapp:1.0
docker ps
docker ps -a
docker logs app
docker inspect app
docker stop app
docker rm app
docker image rm myapp:1.0
```

- `docker ps` → Running containers.
- `docker ps -a` → All containers.
- `docker stop` → Stops container, does not remove it.
- `docker rm` → Removes container.
- `docker image rm` → Removes image.
- `docker image prune -a` → Removes unused images.

An image referenced by a container, including a stopped container, generally cannot be removed normally.

---

## 13. Common Exam Scenarios ⭐

- Need persistent database data → Volume.
- Need resource limits → cgroups.
- Need process isolation → PID namespace.
- Need network isolation → NET namespace.
- Need hostname isolation → UTS namespace.
- Need smaller final image → Multi-stage build.
- Need reproducible image → Digest.
- Need build-time variable → ARG.
- Need runtime variable → ENV.
- Need faster rebuilds → Build cache.
- Need external application access → Port mapping.
- Need reduced privileges → Non-root USER.
- Container modified a file → UpperDir.
- Original image after modification → Unchanged.
- Container removed → Writable layer lost.
- Container stopped → Writable layer remains.
- Missing COPY source file → Build fails.
- Application inaccessible → Check port mapping and listening port.

---

# Final Memorization Table

| Concept | Remember |
|---------|----------|
| Namespace | What can I see? |
| cgroup | How much can I use? |
| OverlayFS | Layered filesystem |
| CoW | Copy before modification |
| LowerDir | Read-only |
| UpperDir | Writable |
| MergedDir | Combined filesystem |
| Image | Template |
| Container | Running instance |
| Volume | Persistent storage |
| Tag | Mutable reference |
| Digest | Content identifier |
| RUN | Build time |
| CMD | Default runtime command |
| ARG | Build time |
| ENV | Build + runtime |
| EXPOSE | Documentation |
| -p | Port publishing |
| Multi-stage | Smaller final image |
| .dockerignore | Exclude build context files |
