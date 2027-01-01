# Week 9 — Container Technology

## 1. Containers vs. VMs
- Container: Shares the host kernel.
- VM: Has its own kernel.
- Containers are lighter and faster.

## 2. Namespaces (Isolation)
What can a process SEE?

- PID → Processes
- NET → Network
- MNT → Filesystem
- UTS → Hostname
- USER → User IDs
- CGROUP → Cgroup visibility
- IPC → Inter-process communication

## 3. cgroups (Resource Control)
How much resources can a process USE?

- CPU → CPU usage
- Memory → RAM usage
- CPU shares → Relative priority
- CPU quota → Maximum CPU limit
- OOM → Memory limit exceeded

Important:
- 1 CPU = 1 billion NanoCPUs.
- 512 MB = 536,870,912 bytes.

## 4. OverlayFS ⭐ IMPORTANT

- LowerDir → Read-only image layers.
- UpperDir → Writable container layer.
- MergedDir → Combined filesystem view.

### Copy-on-Write (CoW)
When modifying an existing file:
1. Copy the file from LowerDir to UpperDir.
2. Modify the copy.
3. Original image remains unchanged.

### Remember
- Images are immutable.
- Each container has its own writable layer.
- Containers can share image layers.
- Removing a container deletes its writable layer.
- Named volumes preserve data after container removal.

---

# Week 10 — Docker Images & Dockerfiles

## 1. Image vs. Container
- Image → Read-only template.
- Container → Runtime instance of an image.

## 2. Tags vs. Digests
- Tag → Mutable reference.
- Digest → Immutable content identifier.
- latest does NOT guarantee newest version.
- Digest provides stronger reproducibility.

## 3. Dockerfile Instructions ⭐

- FROM → Base image.
- RUN → Executes during build.
- COPY → Copies files into image.
- CMD → Default runtime command.
- ENTRYPOINT → Main executable.
- WORKDIR → Working directory.
- ARG → Build-time variable.
- ENV → Build and runtime variable.
- EXPOSE → Documents container port.
- USER → Sets execution user.

## 4. Image Layers
- RUN and COPY create filesystem layers.
- ENV, CMD and EXPOSE are metadata.
- Shared layers reduce storage.

## 5. Build Cache ⭐
- Unchanged steps can reuse cache.
- Changing a step can invalidate subsequent steps.
- Copy dependencies before application code.

## 6. Multi-Stage Build
- Separates build and runtime stages.
- Reduces final image size.
- Excludes unnecessary build tools.

## 7. Port Mapping ⭐
-p HOST_PORT:CONTAINER_PORT

Example:
-p 8080:3000

- Host port = 8080
- Container port = 3000
- EXPOSE does NOT publish ports.

## 8. Other Important Concepts
- .dockerignore → Excludes files from build context.
- Non-root USER → Reduces privileges.
- docker save/load → Save and restore images.
- docker export/import → Container filesystem.
- docker history → Shows image build history.

---

# Quick Exam Revision

- Namespaces → Isolation
- cgroups → Resource limits
- OverlayFS → Layered filesystem
- CoW → Copy before modification
- LowerDir → Read-only
- UpperDir → Writable
- MergedDir → Combined view
- Volume → Persistent data
- RUN → Build time
- CMD → Runtime
- ARG → Build only
- ENV → Build + runtime
- Digest → Reproducibility
- Multi-stage → Smaller image
- EXPOSE → Documentation
- -p → Port publishing
