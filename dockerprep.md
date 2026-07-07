# Docker Preparation Guide

## Table of Contents
- [Topics: Basics to Advanced](#topics)
- [Interview Questions with Answers](#interview-questions)

---

## Topics

### Beginner

1. **What is Docker?** — Containerization vs Virtualization, Docker vs VMs, Benefits
2. **Docker Architecture** — Docker Engine, Daemon, Client, Docker Desktop
3. **Core Concepts** — Images, Containers, Layers, Registry
4. **Installation & Setup** — Linux/Windows/macOS, verifying with `docker version`
5. **Basic Docker CLI Commands** — pull, run, ps, stop, rm, exec, logs, inspect
6. **Docker Images** — Official vs community, tags, layers, `docker build`
7. **Dockerfile Basics** — FROM, RUN, COPY, ADD, CMD, ENTRYPOINT, EXPOSE, ENV, WORKDIR, USER
8. **Container Lifecycle** — Created → Running → Paused → Stopped → Removed
9. **Port Mapping** — `-p host:container`
10. **Environment Variables** — `-e`, `--env-file`

### Intermediate

11. **Docker Volumes** — Named volumes, bind mounts, tmpfs, `docker volume` commands
12. **Docker Networking** — bridge, host, none, user-defined networks, DNS resolution
13. **Docker Compose** — yml structure, services, depends_on, scaling, `.env`
14. **Multi-Stage Builds** — Reducing image size, `COPY --from=<stage>`
15. **Image Optimization** — Minimal layers, alpine/distroless, build cache, cleanup
16. **Docker Registry** — Docker Hub, private registry, tagging conventions
17. **Container Resource Management** — CPU/memory limits, `docker stats`
18. **Health Checks** — `HEALTHCHECK` instruction, interval, timeout, retries
19. **Docker Logging** — Logging drivers, `docker logs`, centralized logging
20. **Container Security Basics** — Non-root user, read-only fs, capabilities

### Advanced

21. **Docker Swarm** — Init, manager/worker nodes, services, rolling updates, overlay networks
22. **Advanced Networking** — Macvlan, IPvlan, overlay, service discovery
23. **Docker Security (Advanced)** — Seccomp, AppArmor, DCT, vulnerability scanning, rootless
24. **Container Orchestration Concepts** — Docker vs Kubernetes, Swarm vs K8s
25. **CI/CD Integration** — Jenkins/GitHub Actions/GitLab CI, DinD vs socket mounting
26. **Docker BuildKit** — Enabling BuildKit, inline cache, build secrets, SSH forwarding
27. **Multi-Platform Builds** — `docker buildx`, QEMU, multi-arch manifests
28. **Docker Contexts** — Multiple endpoints, remote hosts, `docker context use`
29. **Storage Drivers** — overlay2, aufs, devicemapper, btrfs, zfs
30. **Docker API & SDK** — REST API, Python SDK, automation
31. **Monitoring & Observability** — cAdvisor, Prometheus + Grafana, distributed tracing
32. **Advanced Compose Patterns** — Override files, profiles, secrets, extending services
33. **Distroless & Scratch Images** — `FROM scratch`, `gcr.io/distroless`
34. **Image Provenance & SBOM** — SBOM, `docker scout`, sigstore/cosign
35. **Performance Tuning** — Startup time, JVM tuning, sidecar/init patterns

---

## Interview Questions

---

### Beginner Level

---

#### Q1. What is Docker and why is it used? `HIGH`

**Answer:**

Docker is an open-source platform for developing, shipping, and running applications inside **containers**. A container packages an application and all its dependencies (libraries, config, runtime) into a single unit that runs consistently across any environment — developer laptop, CI server, or production cloud.

**Why it is used:**
- **Consistency:** "Works on my machine" problem is eliminated. Same container runs everywhere.
- **Isolation:** Each container is isolated from others and from the host OS.
- **Portability:** Build once, run anywhere (Linux, Windows, macOS, cloud).
- **Speed:** Containers start in milliseconds vs minutes for VMs.
- **Efficiency:** Containers share the host OS kernel, so they use far fewer resources than VMs.
- **Scalability:** Easily scale containers up or down with orchestrators like Docker Swarm or Kubernetes.
- **DevOps enablement:** Simplifies CI/CD pipelines by standardizing build and deployment units.

---

#### Q2. What is the difference between a container and a virtual machine? `HIGH`

**Answer:**

| Feature | Container | Virtual Machine |
|---|---|---|
| OS | Shares host OS kernel | Has its own full OS |
| Size | MBs | GBs |
| Startup time | Milliseconds | Minutes |
| Isolation | Process-level (namespaces/cgroups) | Full hardware-level isolation |
| Performance | Near-native | Overhead due to hypervisor |
| Portability | High (image-based) | Lower (tied to hypervisor) |
| Use case | Microservices, apps | Full OS environments, legacy apps |

**Key point:** A VM virtualizes hardware; a container virtualizes the OS user space. Both provide isolation, but containers are lighter and faster while VMs provide stronger security boundaries.

---

#### Q3. What is a Docker image and how does it differ from a container? `HIGH`

**Answer:**

- **Docker Image:** A read-only, immutable template that contains the application code, runtime, libraries, environment variables, and config files. It is built from a `Dockerfile` and stored in a registry. Think of it as a **class** in OOP.

- **Docker Container:** A running (or stopped) instance of an image. It adds a writable layer on top of the image's read-only layers. Think of it as an **object** instantiated from a class.

```
Image  (read-only layers)  →  docker run  →  Container (image layers + writable layer)
```

One image can spawn many containers. Deleting a container does not delete the image.

---

#### Q4. Explain the Docker architecture (client, daemon, registry). `HIGH`

**Answer:**

Docker uses a **client-server architecture**:

1. **Docker Client (`docker` CLI):** The primary interface users interact with. Sends commands (build, run, pull) via REST API to the daemon.

2. **Docker Daemon (`dockerd`):** The background service that does the heavy lifting — builds images, runs containers, manages volumes and networks. Listens on a Unix socket (`/var/run/docker.sock`) or TCP.

3. **Docker Registry:** A storage and distribution system for images. Docker Hub is the default public registry. Private registries (AWS ECR, GCR, Harbor) can also be used.

4. **Docker Engine:** The combination of the daemon, REST API, and client CLI.

**Flow:**
```
User → docker CLI → REST API → dockerd → pulls image from Registry → starts Container
```

---

#### Q5. What is a Dockerfile? List the most commonly used instructions. `HIGH`

**Answer:**

A `Dockerfile` is a plain-text script containing step-by-step instructions to build a Docker image. Each instruction creates a new layer in the image.

**Most commonly used instructions:**

| Instruction | Purpose |
|---|---|
| `FROM` | Sets the base image |
| `RUN` | Executes a command during build (installs packages, etc.) |
| `COPY` | Copies files from build context into the image |
| `ADD` | Like COPY but also supports URLs and auto-extracts archives |
| `CMD` | Default command to run when container starts (overridable) |
| `ENTRYPOINT` | Fixed command that always runs (CMD becomes its arguments) |
| `EXPOSE` | Documents which port the container listens on |
| `ENV` | Sets environment variables |
| `WORKDIR` | Sets the working directory for subsequent instructions |
| `USER` | Sets the user for subsequent instructions and container runtime |
| `ARG` | Defines a build-time variable |
| `VOLUME` | Creates a mount point for external volumes |

**Example:**
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
USER node
CMD ["node", "server.js"]
```

---

#### Q6. What is the difference between `CMD` and `ENTRYPOINT`? `HIGH`

**Answer:**

Both define what runs when a container starts, but they behave differently:

| | `CMD` | `ENTRYPOINT` |
|---|---|---|
| Purpose | Default arguments/command | Fixed executable that always runs |
| Overridable? | Yes, easily overridden at `docker run` | No (only with `--entrypoint` flag) |
| Used together | Acts as default args to ENTRYPOINT | Acts as the executable |

**CMD alone:**
```dockerfile
CMD ["python", "app.py"]
# docker run myimage python other.py  → overrides CMD
```

**ENTRYPOINT alone:**
```dockerfile
ENTRYPOINT ["python", "app.py"]
# docker run myimage  → runs python app.py (cannot easily change)
```

**ENTRYPOINT + CMD (best practice):**
```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
# docker run myimage           → runs python app.py
# docker run myimage other.py  → runs python other.py
```

Use `ENTRYPOINT` when the container has a single primary purpose. Use `CMD` for default arguments that users might want to override.

---

#### Q7. What is the difference between `COPY` and `ADD` in a Dockerfile? `MEDIUM`

**Answer:**

| Feature | `COPY` | `ADD` |
|---|---|---|
| Basic file copy | Yes | Yes |
| Copy from URL | No | Yes (downloads file) |
| Auto-extract archives | No | Yes (`.tar`, `.tar.gz`, etc.) |
| Recommended? | Yes (preferred) | Only when extra features needed |

**Best practice:** Always use `COPY` unless you specifically need URL downloading or auto-extraction. `ADD` has unexpected behaviors (e.g., silently downloading files from URLs) that can make builds non-deterministic.

```dockerfile
# Preferred
COPY src/ /app/src/

# Only use ADD when you need auto-extract
ADD app.tar.gz /app/
```

---

#### Q8. What is Docker Hub? How do you push an image to it? `MEDIUM`

**Answer:**

**Docker Hub** is the default public container registry hosted by Docker. It stores official images (nginx, postgres, node) and community/private images. Free tier allows unlimited public repos and limited private repos.

**Steps to push an image:**

```bash
# 1. Login to Docker Hub
docker login

# 2. Tag your local image with your Docker Hub username and repo name
docker tag myapp:latest username/myapp:1.0

# 3. Push to Docker Hub
docker push username/myapp:1.0
```

**Pull it anywhere:**
```bash
docker pull username/myapp:1.0
```

---

#### Q9. How do you list all running containers? All containers including stopped? `HIGH`

**Answer:**

```bash
# List only running containers
docker ps

# List ALL containers (running + stopped + created + exited)
docker ps -a

# Useful flags:
docker ps -q          # Only container IDs (quiet mode)
docker ps -a -q       # All container IDs
docker ps --filter "status=exited"   # Only exited containers
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"  # Custom format
```

---

#### Q10. How do you remove a container? How do you remove an image? `HIGH`

**Answer:**

```bash
# Remove a stopped container
docker rm <container_id_or_name>

# Force remove a running container
docker rm -f <container_id_or_name>

# Remove all stopped containers
docker container prune

# Remove a Docker image
docker rmi <image_id_or_name>

# Force remove image (even if containers use it)
docker rmi -f <image_id>

# Remove all unused images
docker image prune

# Remove all unused images including tagged ones
docker image prune -a
```

**Note:** You cannot remove an image that has running containers referencing it — stop and remove the container first.

---

#### Q11. What is port mapping in Docker? Give an example. `HIGH`

**Answer:**

Port mapping (publishing) connects a port on the **host machine** to a port inside the **container**. Without port mapping, the container's port is only accessible inside Docker's internal network.

**Syntax:** `-p <host_port>:<container_port>`

```bash
# Map host port 8080 to container port 80
docker run -p 8080:80 nginx

# Now access nginx at http://localhost:8080

# Map multiple ports
docker run -p 8080:80 -p 443:443 nginx

# Bind to a specific host IP
docker run -p 127.0.0.1:8080:80 nginx

# Random host port (Docker chooses)
docker run -P nginx   # -P publishes all EXPOSE'd ports to random host ports
```

---

#### Q12. How do you pass environment variables to a container? `MEDIUM`

**Answer:**

**Method 1: `-e` flag (inline)**
```bash
docker run -e DB_HOST=localhost -e DB_PORT=5432 myapp
```

**Method 2: `--env-file` (from a file)**
```bash
# .env file contents:
# DB_HOST=localhost
# DB_PORT=5432
docker run --env-file .env myapp
```

**Method 3: In Docker Compose (`docker-compose.yml`)**
```yaml
services:
  app:
    image: myapp
    environment:
      - DB_HOST=localhost
      - DB_PORT=5432
    env_file:
      - .env
```

**Method 4: In Dockerfile (build-time defaults)**
```dockerfile
ENV DB_PORT=5432
```

---

#### Q13. What does `docker exec -it <container> bash` do? `HIGH`

**Answer:**

This command opens an **interactive terminal session** inside a running container.

- `docker exec` — runs a new command in an already-running container
- `-i` — keeps STDIN open (interactive mode)
- `-t` — allocates a pseudo-TTY (terminal)
- `bash` — the command to execute (opens a bash shell)

```bash
docker exec -it my_container bash

# If bash is not available (alpine images), use sh
docker exec -it my_container sh

# Run a one-off command without interactive session
docker exec my_container env
docker exec my_container ls /app
```

**Difference from `docker run`:** `exec` runs inside an existing running container. `run` creates and starts a new container.

---

#### Q14. What is a `.dockerignore` file and why is it important? `MEDIUM`

**Answer:**

`.dockerignore` is a file placed in the build context directory that tells Docker which files and directories to **exclude** from the build context sent to the daemon.

**Why it matters:**
1. **Smaller build context** → faster builds (less data sent to daemon)
2. **Prevents sensitive files** from being accidentally copied into images (`.env`, credentials, private keys)
3. **Avoids cache invalidation** caused by irrelevant file changes (e.g., `README.md` changes)

**Example `.dockerignore`:**
```
node_modules/
.git/
.env
*.log
dist/
coverage/
.DS_Store
__pycache__/
*.pyc
README.md
tests/
```

---

#### Q15. How do you view logs of a running container? `MEDIUM`

**Answer:**

```bash
# View all logs
docker logs <container_name_or_id>

# Follow logs in real time (like tail -f)
docker logs -f <container>

# Show last N lines
docker logs --tail 100 <container>

# Show logs with timestamps
docker logs -t <container>

# Combine: follow last 50 lines with timestamps
docker logs -f --tail 50 -t <container>

# Show logs since a specific time
docker logs --since 2024-01-01T00:00:00 <container>
docker logs --since 30m <container>   # Last 30 minutes
```

---

#### Q16. What is the `latest` tag and what are its risks? `MEDIUM`

**Answer:**

`latest` is the **default tag** applied when you build or pull an image without specifying a tag. It does not guarantee the image is the newest version — it simply means "the image last pushed/tagged as `latest`."

**Risks:**
1. **Non-deterministic builds:** `docker pull nginx:latest` today may pull a different version than tomorrow.
2. **Silent breaking changes:** An app working with one `latest` may break when the underlying image is updated.
3. **No rollback clarity:** You cannot tell which version was deployed by the `latest` tag alone.
4. **CI/CD risk:** Pulling `latest` in pipelines can cause intermittent, hard-to-reproduce failures.

**Best practice:** Always use explicit, immutable tags in production:
```bash
# Bad
FROM node:latest

# Good
FROM node:20.11.0-alpine3.19
```

---

#### Q17. How do you inspect the details of a container or image? `LOW`

**Answer:**

`docker inspect` returns a detailed JSON object with all configuration and state information.

```bash
# Inspect a container
docker inspect <container_name_or_id>

# Inspect an image
docker inspect <image_name_or_id>

# Use --format to extract specific fields
docker inspect --format '{{.NetworkSettings.IPAddress}}' <container>
docker inspect --format '{{.State.Status}}' <container>
docker inspect --format '{{.Config.Env}}' <container>

# Inspect a volume
docker volume inspect <volume_name>

# Inspect a network
docker network inspect <network_name>
```

---

#### Q18. What happens when you run `docker run` with an image not present locally? `MEDIUM`

**Answer:**

Docker automatically pulls the image from the configured registry (Docker Hub by default) before creating the container. The process is:

1. Docker client sends `run` command to the daemon
2. Daemon checks local image cache — image not found
3. Daemon contacts the registry and **pulls** the image (downloads all layers)
4. Layers are stored in local cache
5. Container is created and started from the image

```bash
docker run nginx
# Unable to find image 'nginx:latest' locally
# latest: Pulling from library/nginx
# Layers downloaded...
# Container starts
```

Subsequent `docker run nginx` commands use the cached local image without downloading again (unless the image has been updated and you run `docker pull` first).

---

#### Q19. What is the difference between `docker stop` and `docker kill`? `MEDIUM`

**Answer:**

| | `docker stop` | `docker kill` |
|---|---|---|
| Signal sent | `SIGTERM` (graceful) | `SIGKILL` (immediate) by default |
| Behavior | Asks the process to shut down cleanly, waits 10s, then sends SIGKILL | Immediately terminates the process |
| Use case | Normal shutdown — app can clean up, close connections | Forced stop when container is unresponsive |
| Timeout | Default 10s (configurable with `-t`) | No waiting |

```bash
# Graceful stop (waits up to 10 seconds)
docker stop my_container

# Graceful stop with custom timeout
docker stop -t 30 my_container

# Force kill immediately
docker kill my_container

# Send a custom signal
docker kill --signal SIGHUP my_container
```

**Best practice:** Always use `docker stop` first. Use `docker kill` only when a container is hung.

---

#### Q20. What is image layering and how does caching work in Docker builds? `HIGH`

**Answer:**

**Image Layering:**

Each instruction in a Dockerfile creates a new **read-only layer** stacked on top of the previous one. All layers together form the image.

```
Layer 4: COPY . /app          ← top (most recent)
Layer 3: RUN npm install
Layer 2: COPY package.json .
Layer 1: FROM node:20-alpine  ← base
```

**How caching works:**

Docker caches each layer. During a rebuild, Docker checks if an instruction and its inputs have changed:
- If **unchanged** → reuses the cached layer (fast)
- If **changed** → rebuilds that layer and **all layers after it**

**Practical implication — order matters:**
```dockerfile
# Bad: changing any source file invalidates npm install cache
COPY . .
RUN npm install

# Good: package.json changes rarely, so npm install cache is preserved
COPY package*.json ./
RUN npm install
COPY . .
```

**Rule:** Put instructions that change frequently **near the bottom** of the Dockerfile. Put stable instructions (base image, package install) **near the top**.

---

### Intermediate Level

---

#### Q21. What are Docker volumes and why are they needed? `HIGH`

**Answer:**

Docker containers are **ephemeral** — when a container is removed, all data written inside it is lost. **Volumes** provide persistent storage that exists independently of the container lifecycle.

**Why volumes are needed:**
- Persist database data (PostgreSQL, MySQL) across container restarts/removals
- Share data between containers
- Store logs, uploads, and generated files outside the container
- Performance: volumes bypass the copy-on-write (CoW) filesystem, giving better I/O performance than writing to the container layer

**Volume types:**
```bash
# 1. Named volume (managed by Docker, stored in /var/lib/docker/volumes/)
docker run -v mydata:/var/lib/postgresql/data postgres

# 2. Bind mount (specific host path)
docker run -v /host/path:/container/path nginx

# 3. tmpfs mount (in-memory, not persisted)
docker run --tmpfs /tmp myapp
```

**Docker volume commands:**
```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata
docker volume prune   # remove all unused volumes
```

---

#### Q22. What is the difference between a bind mount and a named volume? `HIGH`

**Answer:**

| Feature | Named Volume | Bind Mount |
|---|---|---|
| Managed by | Docker | User/Host OS |
| Location | `/var/lib/docker/volumes/` | Any path on host |
| Portability | Portable (Docker manages path) | Tied to host path |
| Performance | Optimized by Docker | Depends on host filesystem |
| Use in production | Recommended | Dev/testing preferred |
| Initial content | Docker can pre-populate from image | Host directory used as-is |

```bash
# Named volume
docker run -v mydb_data:/var/lib/mysql mysql

# Bind mount
docker run -v $(pwd)/src:/app/src myapp    # good for live code reload in dev
```

**Rule of thumb:** Use **named volumes** in production for databases and persistent state. Use **bind mounts** in development for live code editing.

---

#### Q23. Explain the Docker networking modes (bridge, host, none). `HIGH`

**Answer:**

**1. Bridge (default):**
- Docker creates a virtual network (`docker0`) on the host
- Each container gets its own IP within that network
- Containers can communicate with each other via IP or container name (on user-defined bridges)
- Host communicates via port mapping (`-p`)

```bash
docker run --network bridge nginx
```

**2. Host:**
- Container shares the host's network stack directly
- No network isolation — container uses host's IP and ports directly
- Better performance, but no port mapping needed (or possible)
- Linux only (not supported on Docker Desktop for Mac/Windows)

```bash
docker run --network host nginx
# nginx now directly listens on host's port 80
```

**3. None:**
- Container has no network interface except loopback
- Completely network-isolated
- Used for batch jobs or security-sensitive containers that need no network

```bash
docker run --network none myapp
```

**4. User-defined bridge (best practice):**
```bash
docker network create mynet
docker run --network mynet --name app myapp
docker run --network mynet --name db postgres
# "app" container can reach "db" by name
```

---

#### Q24. How do containers on the same network communicate by name? `HIGH`

**Answer:**

Docker has a built-in **DNS server** that resolves container names to their internal IP addresses — but only on **user-defined networks**, not the default bridge network.

```bash
# Create a user-defined network
docker network create mynet

# Start containers on the same network
docker run -d --name db --network mynet postgres
docker run -d --name api --network mynet myapi

# Inside the "api" container, you can reach "db" by name:
# psql -h db -U postgres
```

**Why the default bridge network doesn't support DNS:**
The default `bridge` network requires containers to use `--link` (deprecated) or hardcoded IPs. User-defined bridges automatically enable DNS-based service discovery.

**In Docker Compose:** All services are automatically placed on a shared user-defined network, so they can reference each other by service name directly.

---

#### Q25. What is Docker Compose and when would you use it? `HIGH`

**Answer:**

Docker Compose is a tool for defining and running **multi-container applications** using a single YAML file (`docker-compose.yml`). It manages the full lifecycle (build, start, stop, network, volumes) of all services together.

**When to use:**
- Local development environments (app + database + cache + message queue)
- Running integration tests with multiple services
- Simple production deployments on a single host

**Example `docker-compose.yml`:**
```yaml
version: "3.9"
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      - DB_HOST=db
    depends_on:
      - db

  db:
    image: postgres:16
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: secret

volumes:
  pgdata:
```

**Key commands:**
```bash
docker compose up -d       # Start all services in background
docker compose down        # Stop and remove containers
docker compose logs -f     # Stream logs from all services
docker compose build       # Rebuild images
docker compose ps          # List service status
```

---

#### Q26. Explain `depends_on` in Docker Compose. What are its limitations? `HIGH`

**Answer:**

`depends_on` controls the **startup order** of services in Docker Compose. Docker starts services in dependency order.

```yaml
services:
  api:
    build: .
    depends_on:
      - db
      - redis

  db:
    image: postgres:16

  redis:
    image: redis:7
```

**Limitations:**

1. **`depends_on` only waits for the container to START, not for the service inside it to be READY.** PostgreSQL container may start but the database process may take another few seconds to be ready to accept connections. Your API may fail to connect.

2. **Solution — use health checks with `condition: service_healthy`:**
```yaml
services:
  api:
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5
```

3. Alternatively, build retry logic into your application (connection retry with backoff).

---

#### Q27. How do you scale a service in Docker Compose? `MEDIUM`

**Answer:**

```bash
# Scale a specific service to 3 instances
docker compose up -d --scale api=3

# Or define replica count in compose file (Compose v3 with deploy)
```

```yaml
services:
  api:
    image: myapi
    deploy:
      replicas: 3
```

**Important limitation:** When scaling, you cannot use a fixed `ports` mapping like `"8080:8080"` — only one container can bind to host port 8080. Use a load balancer (nginx, Traefik) or let Docker assign random host ports:

```yaml
services:
  api:
    image: myapi
    ports:
      - "8080"    # No host port specified — Docker assigns random ports
```

For true production scaling, use **Docker Swarm** or **Kubernetes** instead.

---

#### Q28. What is a multi-stage build and what problem does it solve? `HIGH`

**Answer:**

A multi-stage build uses **multiple `FROM` statements** in a single Dockerfile, where each stage can copy artifacts from previous stages. The final image only contains what you explicitly copy from earlier stages.

**Problem it solves:** Build tools (compilers, SDKs, test frameworks) inflate image size. Without multi-stage builds, you'd either have a giant production image or maintain separate Dockerfiles.

**Example (Go app):**
```dockerfile
# Stage 1: Build
FROM golang:1.22 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server .

# Stage 2: Runtime (tiny image)
FROM gcr.io/distroless/static:nonroot
COPY --from=builder /app/server /server
ENTRYPOINT ["/server"]
```

**Result:** Build image may be ~900MB; final image is ~5MB.

**Example (Node.js):**
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```

---

#### Q29. How do you reduce Docker image size? `HIGH`

**Answer:**

1. **Use a minimal base image:**
```dockerfile
FROM node:20-alpine    # ~50MB vs node:20 ~350MB
FROM python:3.12-slim  # slim variant
FROM scratch           # empty (for static binaries)
```

2. **Multi-stage builds** — copy only final artifacts, not build tools

3. **Minimize layers** — chain `RUN` commands with `&&` and clean up in the same layer:
```dockerfile
# Bad — cleanup in separate layer doesn't reduce size
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*

# Good — cleanup in same layer
RUN apt-get update && apt-get install -y curl \
    && rm -rf /var/lib/apt/lists/*
```

4. **Use `.dockerignore`** to exclude `node_modules`, `.git`, test files

5. **Avoid installing unnecessary packages** — use `--no-install-recommends` with apt

6. **Remove caches and temp files** within `RUN` instructions

7. **Use specific COPY** instead of `COPY . .` when possible

8. **Use `docker image ls` and tools like `dive`** to analyze layer sizes

---

#### Q30. What is a health check in Docker and how do you configure it? `MEDIUM`

**Answer:**

A health check tells Docker how to test whether a container is working correctly. Docker runs the check at intervals and marks the container as `healthy`, `unhealthy`, or `starting`.

**In Dockerfile:**
```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```

**Options:**
- `--interval`: How often to run the check (default: 30s)
- `--timeout`: How long to wait for a response (default: 30s)
- `--start-period`: Grace period before first check (default: 0s)
- `--retries`: Consecutive failures needed to mark unhealthy (default: 3)

**In Docker Compose:**
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 10s
```

**Checking health status:**
```bash
docker inspect --format='{{.State.Health.Status}}' <container>
docker ps   # Shows health status in the STATUS column
```

---

#### Q31. How do you restrict CPU and memory usage for a container? `MEDIUM`

**Answer:**

**Memory limits:**
```bash
# Hard memory limit (container is killed if exceeded)
docker run -m 512m myapp
docker run --memory 1g myapp

# Memory + swap limit
docker run --memory 512m --memory-swap 1g myapp
# swap = total (memory+swap) - memory, so swap here = 512m

# Disable swap
docker run --memory 512m --memory-swap 512m myapp
```

**CPU limits:**
```bash
# Limit to 1.5 CPU cores
docker run --cpus 1.5 myapp

# CPU shares (relative weight, default 1024)
docker run --cpu-shares 512 myapp   # Gets half of default

# Pin to specific CPU cores
docker run --cpuset-cpus "0,2" myapp   # Uses CPU 0 and 2
```

**In Docker Compose:**
```yaml
services:
  api:
    image: myapi
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 512M
        reservations:
          cpus: "0.5"
          memory: 256M
```

**Monitor usage:**
```bash
docker stats            # Live stats for all containers
docker stats <name>     # Specific container
```

---

#### Q32. What logging drivers does Docker support? Which is the default? `MEDIUM`

**Answer:**

**Default logging driver:** `json-file` — logs stored as JSON in `/var/lib/docker/containers/<id>/<id>-json.log` on the host.

**Available logging drivers:**

| Driver | Description |
|---|---|
| `json-file` | Default. JSON files on host. Supports `docker logs`. |
| `local` | Optimized local storage with compression |
| `syslog` | Sends to syslog daemon |
| `journald` | Sends to systemd journal |
| `fluentd` | Sends to Fluentd |
| `awslogs` | Sends to AWS CloudWatch |
| `splunk` | Sends to Splunk |
| `gelf` | Graylog Extended Log Format |
| `none` | Disables all logging |

**Configure globally (daemon.json):**
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

**Per container:**
```bash
docker run --log-driver fluentd --log-opt fluentd-address=localhost:24224 myapp
```

**Note:** `docker logs` command only works with `json-file` and `journald` drivers.

---

#### Q33. How do you run a container as a non-root user? `HIGH`

**Answer:**

Running as root inside a container is a security risk. If the container is compromised, the attacker may gain root-level access.

**Method 1: In Dockerfile**
```dockerfile
FROM node:20-alpine

# Create a non-root user and group
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app
COPY --chown=appuser:appgroup . .
RUN npm ci

# Switch to non-root user
USER appuser

CMD ["node", "server.js"]
```

**Method 2: At runtime with `--user`**
```bash
docker run --user 1001:1001 myimage
docker run --user appuser myimage
```

**Method 3: In Docker Compose**
```yaml
services:
  api:
    image: myapi
    user: "1001:1001"
```

**Verify:**
```bash
docker exec mycontainer whoami
# Should output: appuser (not root)
```

---

#### Q34. What is the difference between `docker-compose up` and `docker-compose run`? `MEDIUM`

**Answer:**

| Feature | `docker compose up` | `docker compose run` |
|---|---|---|
| Purpose | Start all defined services | Run a one-off command in a service |
| Services started | All services (+ dependencies) | Only the specified service (+ its `depends_on`) |
| Ports published | Yes (as defined in compose file) | No (unless `--service-ports` flag used) |
| Detach mode | `-d` flag available | Attached by default |
| Use case | Starting the full application | Running migrations, shell, one-off scripts |

```bash
# Start everything
docker compose up -d

# Run a one-off command (e.g., database migration)
docker compose run --rm api python manage.py migrate

# Open a shell in the api service container
docker compose run --rm api bash
```

`--rm` removes the temporary container after the command completes.

---

#### Q35. What does `docker system prune` do? `MEDIUM`

**Answer:**

`docker system prune` removes all unused Docker objects to free up disk space.

**What it removes:**
- Stopped containers
- Unused networks
- Dangling images (untagged images not referenced by any container)
- Build cache

```bash
# Basic prune (prompts for confirmation)
docker system prune

# Prune without confirmation prompt
docker system prune -f

# Also remove unused volumes (not removed by default — data loss risk)
docker system prune --volumes

# Also remove all unused images (not just dangling)
docker system prune -a

# Check disk usage before pruning
docker system df
```

**Other targeted prune commands:**
```bash
docker container prune    # Remove stopped containers
docker image prune        # Remove dangling images
docker image prune -a     # Remove all unused images
docker volume prune       # Remove unused volumes
docker network prune      # Remove unused networks
```

---

#### Q36. How do you share data between two containers? `HIGH`

**Answer:**

**Method 1: Shared named volume (recommended)**
```bash
docker volume create shared_data

docker run -d --name writer -v shared_data:/data ubuntu \
  sh -c "echo hello > /data/message.txt"

docker run --name reader -v shared_data:/data ubuntu \
  cat /data/message.txt
```

**Method 2: In Docker Compose**
```yaml
services:
  app:
    image: myapp
    volumes:
      - shared:/data

  worker:
    image: myworker
    volumes:
      - shared:/data

volumes:
  shared:
```

**Method 3: `--volumes-from` (deprecated pattern)**
```bash
docker run --name data_container -v /data ubuntu
docker run --volumes-from data_container ubuntu ls /data
```

**Recommendation:** Use named volumes in Compose — it's explicit, portable, and managed by Docker.

---

#### Q37. What is the difference between `EXPOSE` and publishing a port with `-p`? `HIGH`

**Answer:**

| | `EXPOSE` | `-p` / `--publish` |
|---|---|---|
| Where used | Dockerfile | `docker run` command |
| Effect | Documentation only — does NOT open any port | Actually maps host port to container port |
| Accessible from host? | No | Yes |
| Purpose | Signals intent; used by orchestrators and `docker run -P` | Makes the service reachable from outside |

```dockerfile
# EXPOSE only documents that the app listens on 8080
# It does NOT make port 8080 accessible from the host
EXPOSE 8080
```

```bash
# This actually opens port 8080 on the host
docker run -p 8080:8080 myapp

# -P (capital) publishes all EXPOSE'd ports to random host ports
docker run -P myapp
```

**Summary:** `EXPOSE` is metadata; `-p` is the actual network configuration. You need `-p` (or `-P`) for the port to be reachable from outside the container.

---

#### Q38. How do you override the default command when starting a container? `MEDIUM`

**Answer:**

Pass the new command as arguments after the image name in `docker run`:

```bash
# Dockerfile has: CMD ["python", "app.py"]

# Override CMD at runtime
docker run myimage python other_script.py

# Run a shell instead
docker run -it myimage bash

# In Docker Compose — override command
docker compose run api python manage.py shell
```

**Overriding ENTRYPOINT** requires the `--entrypoint` flag:
```bash
# Dockerfile has: ENTRYPOINT ["python"]

# Override ENTRYPOINT entirely
docker run --entrypoint bash myimage

# Override ENTRYPOINT and pass arguments
docker run --entrypoint /bin/sh myimage -c "echo hello"
```

---

#### Q39. What is a private Docker registry and how do you set one up? `MEDIUM`

**Answer:**

A private registry is a self-hosted Docker image repository for storing proprietary or internal images, keeping them off public Docker Hub.

**Option 1: Docker's official registry image (simplest)**
```bash
docker run -d -p 5000:5000 --name registry \
  -v /registry-data:/var/lib/registry \
  registry:2
```

**Use it:**
```bash
docker tag myapp localhost:5000/myapp:1.0
docker push localhost:5000/myapp:1.0
docker pull localhost:5000/myapp:1.0
```

**Option 2: Harbor (enterprise-grade)**
- Provides web UI, RBAC, vulnerability scanning, image signing
- Deployed via Docker Compose or Kubernetes

**Option 3: Cloud-managed registries**
- AWS ECR (Elastic Container Registry)
- Google Artifact Registry
- Azure Container Registry
- GitHub Container Registry (ghcr.io)

**Login to private registry:**
```bash
docker login registry.example.com
docker login -u AWS -p $(aws ecr get-login-password) 123456789.dkr.ecr.us-east-1.amazonaws.com
```

---

#### Q40. Explain container orchestration. What problems does it solve? `HIGH`

**Answer:**

Container orchestration is the automated management of containerized applications at scale — handling deployment, scaling, networking, health, and recovery across multiple hosts.

**Problems it solves:**
1. **Scheduling:** Deciding which host a container should run on based on available resources
2. **Scaling:** Automatically adding/removing container instances based on load
3. **Self-healing:** Restarting failed containers, replacing unhealthy nodes
4. **Service discovery & load balancing:** Routing traffic to healthy container instances
5. **Rolling updates & rollbacks:** Deploying new versions without downtime
6. **Secret & config management:** Distributing credentials safely across containers
7. **Resource management:** Enforcing CPU/memory limits across the cluster

**Tools:**
- **Docker Swarm:** Built into Docker, simpler, good for small-medium deployments
- **Kubernetes (K8s):** Industry standard, feature-rich, complex, for large-scale production
- **AWS ECS/Fargate:** Managed container orchestration on AWS
- **Nomad:** HashiCorp's lightweight orchestrator

---

#### Q41. How does Docker handle container restarts? What are the restart policies? `MEDIUM`

**Answer:**

Docker restart policies define what Docker does when a container exits.

```bash
docker run --restart <policy> myapp
```

| Policy | Behavior |
|---|---|
| `no` | Never restart (default) |
| `on-failure` | Restart only if container exits with non-zero exit code |
| `on-failure:5` | Restart on failure, max 5 times |
| `always` | Always restart, even on clean exit. Starts on Docker daemon start. |
| `unless-stopped` | Like `always`, but does NOT restart if manually stopped |

```bash
# Always restart (good for long-running services)
docker run --restart always nginx

# Restart on failure, max 3 attempts
docker run --restart on-failure:3 myapp

# In Docker Compose
services:
  api:
    restart: unless-stopped
```

**Note:** `always` vs `unless-stopped`: If you manually `docker stop` a container, `always` will restart it when the daemon restarts (e.g., after reboot). `unless-stopped` respects the manual stop.

---

#### Q42. What is the `docker inspect` command used for? `LOW`

**Answer:**

`docker inspect` returns low-level JSON information about Docker objects (containers, images, volumes, networks).

```bash
# Inspect a container
docker inspect my_container

# Inspect an image
docker inspect nginx:latest

# Inspect a network
docker network inspect mynetwork

# Extract specific field using Go template format
docker inspect --format '{{.State.Status}}' my_container
docker inspect --format '{{.NetworkSettings.IPAddress}}' my_container
docker inspect --format '{{.Config.Env}}' my_container
docker inspect --format '{{.Mounts}}' my_container
docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' my_container
```

**Common use cases:**
- Find container's IP address
- Check which ports are mapped
- View environment variables
- Inspect mounted volumes
- Debug network configuration
- Check health check status

---

#### Q43. How do you update a running service with zero downtime in Docker Compose? `MEDIUM`

**Answer:**

Docker Compose itself has limited zero-downtime support. The standard approach:

**Step 1: Scale up new containers first**
```bash
# Rebuild the image with new code
docker compose build api

# Pull updated image (if using registry)
docker compose pull api

# Restart with rolling approach (Compose v2+)
docker compose up -d --no-deps api
```

**Step 2: Use `--scale` trick**
```bash
docker compose up -d --scale api=2 --no-recreate
# Now 2 instances are running (old + new)
# Remove old instance
docker compose up -d --scale api=1
```

**True zero-downtime requires:**
- A **load balancer** (nginx, Traefik) in front of the service
- Multiple replicas running so traffic shifts from old to new containers
- Health checks so load balancer only routes to healthy instances

**For production zero-downtime:** Use **Docker Swarm** (`docker service update --image`) or **Kubernetes** rolling deployments — they handle this natively.

---

#### Q44. What is BuildKit and what advantages does it offer? `MEDIUM`

**Answer:**

BuildKit is Docker's next-generation build engine, available since Docker 18.09 and the default since Docker 23.0.

**Enable it (older Docker versions):**
```bash
DOCKER_BUILDKIT=1 docker build .
# Or in daemon.json: { "features": { "buildkit": true } }
```

**Advantages over legacy builder:**

1. **Parallel build stages** — independent stages run concurrently
2. **Better caching** — more granular cache invalidation
3. **Build secrets** — pass secrets (SSH keys, tokens) without embedding them in layers
4. **SSH forwarding** — use host SSH agent during build without copying keys
5. **Inline cache** — embed cache metadata in the image for use in CI
6. **`--mount` cache** — cache package manager directories across builds
7. **Faster builds** — skips unused stages

```dockerfile
# Mount pip cache across builds (BuildKit feature)
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

# Use a secret file without it ending up in the image
RUN --mount=type=secret,id=mytoken \
    TOKEN=$(cat /run/secrets/mytoken) && curl -H "Auth: $TOKEN" https://api.example.com
```

---

#### Q45. How should Docker image tags be versioned in production? `MEDIUM`

**Answer:**

**Bad practice:** Using `latest` tag — non-deterministic, no rollback clarity.

**Good practice — Semantic Versioning:**
```bash
myapp:1.0.0        # Full semver
myapp:1.0          # Minor version (floating)
myapp:1            # Major version (floating)
```

**Best practice — Git commit SHA (immutable):**
```bash
myapp:a3f4c9b      # Git short SHA — exactly reproducible
```

**Combined approach (most common in production):**
```bash
docker build \
  -t myapp:latest \
  -t myapp:1.2.3 \
  -t myapp:$(git rev-parse --short HEAD) .
```

**Tagging strategy per environment:**
```
dev     → myapp:dev-<sha>
staging → myapp:staging-<sha> or myapp:rc-1.2.3
prod    → myapp:1.2.3  (immutable semantic version)
```

**Key principle:** Production deployments should always reference an immutable tag (SHA or exact semver). Never deploy `latest` to production.

---

### Advanced Level

---

#### Q46. How does Docker Swarm work? What are manager and worker nodes? `HIGH`

**Answer:**

Docker Swarm is Docker's native clustering and orchestration mode. A swarm is a group of Docker hosts running in **swarm mode**, collectively forming a single virtual Docker host.

**Initialization:**
```bash
# On the manager node
docker swarm init --advertise-addr <manager-ip>

# This outputs a join token. On worker nodes:
docker swarm join --token <token> <manager-ip>:2377
```

**Manager Nodes:**
- Maintain cluster state using the **Raft consensus algorithm**
- Schedule services onto worker nodes
- Handle service discovery, routing mesh, rolling updates
- Odd number recommended (1, 3, 5) for fault tolerance
- With 3 managers, swarm tolerates 1 manager failure

**Worker Nodes:**
- Only run container workloads (tasks)
- Do not participate in cluster state management
- Can be promoted to managers and demoted

**Key concepts:**
- **Service:** The desired state definition (image, replicas, ports)
- **Task:** A single container instance of a service
- **Routing mesh:** Swarm exposes published ports on every node, regardless of which node runs the container

```bash
# Deploy a service with 3 replicas
docker service create --name api --replicas 3 -p 8080:8080 myapi

# List services and tasks
docker service ls
docker service ps api
```

---

#### Q47. What is an overlay network in Docker Swarm? `HIGH`

**Answer:**

An **overlay network** is a distributed virtual network that spans multiple Docker hosts (nodes) in a Swarm. It enables containers on different physical hosts to communicate as if they were on the same local network.

**How it works:**
- Uses **VXLAN** (Virtual Extensible LAN) encapsulation to tunnel layer-2 frames over layer-3 (UDP port 4789)
- Docker Swarm manages the overlay automatically — you just attach services to it
- Each service on the overlay gets a **virtual IP (VIP)** that load-balances across all replicas

```bash
# Create an overlay network
docker network create --driver overlay myoverlay

# Deploy services on the overlay network
docker service create --name api --network myoverlay myapi
docker service create --name db --network myoverlay postgres

# "api" containers on any node can reach "db" by name
```

**Encrypted overlay (for sensitive data):**
```bash
docker network create --driver overlay --opt encrypted myoverlay
```

**Required ports for Swarm/overlay:**
- TCP 2377 — cluster management
- TCP/UDP 7946 — node communication
- UDP 4789 — overlay network (VXLAN)

---

#### Q48. How do you perform a rolling update in Docker Swarm? `HIGH`

**Answer:**

Docker Swarm supports rolling updates natively — it replaces tasks (containers) in batches, ensuring the service remains available throughout.

```bash
# Update the image of a running service
docker service update --image myapi:2.0 api

# Configure rolling update behavior
docker service update \
  --image myapi:2.0 \
  --update-parallelism 2 \       # Update 2 tasks at a time
  --update-delay 10s \           # Wait 10s between batches
  --update-failure-action rollback \   # Auto-rollback on failure
  --update-monitor 30s \         # Monitor each updated task for 30s
  api
```

**Set update config at service creation:**
```bash
docker service create \
  --name api \
  --replicas 6 \
  --update-parallelism 2 \
  --update-delay 10s \
  --update-failure-action rollback \
  myapi:1.0
```

**Manual rollback:**
```bash
docker service rollback api
```

**Monitor update progress:**
```bash
docker service ps api    # Shows which tasks are updating
docker service inspect api --pretty
```

---

#### Q49. What are Swarm secrets and how are they different from environment variables? `HIGH`

**Answer:**

Swarm **secrets** are a secure mechanism to store and distribute sensitive data (passwords, API keys, TLS certs) to containers — without exposing them as plain text in environment variables, images, or compose files.

**Key differences:**

| | Environment Variables | Swarm Secrets |
|---|---|---|
| Storage | Plain text in container config | Encrypted in Raft log (Swarm state) |
| Transmission | Plain text | TLS-encrypted |
| Accessible via | `process env` (visible in `/proc`) | Mounted as files at `/run/secrets/<name>` |
| Visibility in `docker inspect` | Visible in plain text | Not exposed |
| Scope | Single container | Available to services across the swarm |

```bash
# Create a secret
echo "my_db_password" | docker secret create db_password -

# Or from a file
docker secret create ssl_cert ./server.crt

# Use secret in a service
docker service create \
  --name api \
  --secret db_password \
  myapi

# Inside the container, read it as a file:
# cat /run/secrets/db_password
```

**In Docker Compose (Swarm mode):**
```yaml
services:
  api:
    image: myapi
    secrets:
      - db_password

secrets:
  db_password:
    external: true
```

---

#### Q50. Explain namespaces and cgroups and how Docker uses them. `HIGH`

**Answer:**

Docker containers are not a separate technology — they are isolated processes on the host using two Linux kernel features: **namespaces** and **cgroups**.

**Namespaces — provide isolation (what a process can SEE):**

| Namespace | Isolates |
|---|---|
| `pid` | Process IDs — container sees only its own processes |
| `net` | Network interfaces, routing tables, ports |
| `mnt` | Filesystem mount points |
| `uts` | Hostname and domain name |
| `ipc` | Inter-process communication (shared memory, semaphores) |
| `user` | User/group IDs (rootless Docker) |

**cgroups (Control Groups) — provide resource limits (what a process can USE):**
- Limit and monitor CPU, memory, disk I/O, network bandwidth
- `--memory`, `--cpus` flags translate to cgroup configurations

**How Docker uses them:**
```
docker run --name app -m 512m --cpus 1 myapp
       ↓
Docker daemon creates:
- New namespaces (pid, net, mnt, uts, ipc) for isolation
- cgroup with memory limit 512m and cpu quota
- Runs the process inside these namespaces/cgroups
```

Containers share the host kernel — they are not full VMs. The kernel sees all container processes, but each container sees only its own namespace scope.

---

#### Q51. Docker socket mounting vs Docker-in-Docker (DinD) — differences and security implications? `HIGH`

**Answer:**

Both allow running Docker commands from inside a container (e.g., in CI pipelines).

**Docker Socket Mounting (`-v /var/run/docker.sock:/var/run/docker.sock`):**
- The container shares the host's Docker daemon
- Running `docker build` inside the container actually builds on the HOST daemon
- Fast, no nested virtualization overhead
- **Security risk:** Mounting the Docker socket gives the container **root access to the host**. Any process inside can escape the container by running `docker run -v /:/host ...`

```bash
# CI runner with socket mounting
docker run -v /var/run/docker.sock:/var/run/docker.sock docker:cli docker build .
```

**Docker-in-Docker (DinD):**
- Runs a full Docker daemon inside the container (`--privileged`)
- Completely isolated from host Docker daemon
- Slower, storage layer issues (overlayfs inside overlayfs)
- Still requires `--privileged` which grants near-host-level access

```bash
# DinD setup
docker run --privileged docker:dind
```

**Better alternatives for CI:**
- **Kaniko** — builds images without Docker daemon or root access
- **Buildah** — daemonless image builder
- **img** — rootless image builder
- Use a dedicated build service (AWS CodeBuild, GitHub Actions runners)

---

#### Q52. How do you scan Docker images for vulnerabilities? `HIGH`

**Answer:**

**1. Docker Scout (built-in, Docker Hub integrated):**
```bash
# Scan a local image
docker scout cves myapp:latest

# Compare two versions
docker scout compare myapp:1.0 myapp:2.0

# Quick summary
docker scout quickview myapp:latest
```

**2. Trivy (most popular open-source scanner):**
```bash
# Install and scan
trivy image myapp:latest

# Scan with severity filter
trivy image --severity HIGH,CRITICAL myapp:latest

# Output as JSON
trivy image -f json -o results.json myapp:latest

# Scan a tarball
trivy image --input myapp.tar
```

**3. Snyk:**
```bash
snyk container test myapp:latest
snyk container monitor myapp:latest
```

**4. Grype:**
```bash
grype myapp:latest
grype myapp:latest --fail-on high
```

**5. AWS ECR built-in scanning:** Enable in ECR settings — scans on push automatically.

**Best practice:** Integrate scanning into CI pipeline and fail builds on HIGH/CRITICAL vulnerabilities.

---

#### Q53. What is Docker Content Trust (DCT) and image signing? `MEDIUM`

**Answer:**

**Docker Content Trust (DCT)** uses **Notary** to cryptographically sign Docker images and verify their integrity before pulling. It ensures you only run images from trusted sources that haven't been tampered with.

**Enable DCT:**
```bash
export DOCKER_CONTENT_TRUST=1

# Now all push/pull operations verify signatures
docker push myrepo/myimage:1.0   # Signs the image
docker pull myrepo/myimage:1.0   # Verifies signature before pulling
```

**How it works:**
1. Publisher signs image with their private key when pushing
2. Notary server stores the signed metadata
3. Client verifies the signature against the public key before pulling
4. If verification fails, the pull is rejected

**Modern alternative — Sigstore/Cosign:**
```bash
# Sign an image with cosign (keyless, using OIDC)
cosign sign myrepo/myimage:sha256-abc123

# Verify
cosign verify myrepo/myimage:sha256-abc123 --certificate-identity ...
```

Cosign is the modern standard, especially in Kubernetes environments with policy enforcement via **Kyverno** or **OPA Gatekeeper**.

---

#### Q54. Explain rootless Docker. Why would you use it? `MEDIUM`

**Answer:**

**Rootless Docker** runs both the Docker daemon and containers entirely as a **non-root user**, without requiring any root or `sudo` privileges.

**Standard Docker:** The `dockerd` daemon runs as root. Even if you run containers as non-root, the daemon itself is root — a daemon compromise = system compromise.

**Rootless Docker:** Uses user namespaces to map the container's root to a non-privileged host user.

**Setup:**
```bash
# Install rootless Docker
dockerd-rootless-setuptool.sh install

# Use it
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/docker.sock
docker run hello-world
```

**Why use it:**
1. **Security:** Daemon compromise cannot affect root-owned files on the host
2. **Multi-user systems:** Multiple users can run their own Docker daemons without conflicts
3. **Compliance:** Environments that prohibit root daemons (HPC clusters, shared servers)

**Limitations:**
- Some features not supported: `--network host`, `--privileged`, cgroup v1 resource limits
- Performance slightly lower due to user namespace mapping
- Overlay2 may need `fuse-overlayfs` instead

---

#### Q55. How does the overlay2 storage driver work? `MEDIUM`

**Answer:**

`overlay2` is the default and recommended Docker storage driver on modern Linux systems. It uses the Linux kernel's **OverlayFS** to layer filesystems efficiently.

**How it works:**

OverlayFS merges multiple directory layers into a single unified view:
- **Lower dirs (read-only):** Image layers (each Dockerfile instruction creates one)
- **Upper dir (read-write):** The container's writable layer
- **Merged dir:** The unified view the container sees

```
Container sees:  /merged  ← unified view
                    ↑
Upper dir (rw):  /upper   ← container writes go here
Lower dirs (ro): /lower3, /lower2, /lower1  ← image layers
```

**Copy-on-Write (CoW):**
When a container modifies a file from a lower (read-only) layer:
1. The file is copied up to the upper (writable) layer
2. The modification is made on the copied file
3. The original in the lower layer is unchanged
4. Other containers using the same image see the original

**Why overlay2 is preferred:**
- Efficient: Multiple containers sharing the same image share the read-only layers (no duplication)
- Fast: CoW is done at file level
- Supported by most modern kernels (requires kernel 4.0+)

---

#### Q56. What is `docker buildx` and how do you build multi-platform images? `HIGH`

**Answer:**

`docker buildx` is Docker's extended build client built on BuildKit. It enables building images for multiple CPU architectures (platforms) from a single machine.

**Why it matters:** You may develop on an Apple M2 (ARM64) but deploy to Linux servers (AMD64). Multi-platform images ensure one image tag works everywhere.

**Setup:**
```bash
# Create and use a multi-platform builder
docker buildx create --name multibuilder --use
docker buildx inspect --bootstrap
```

**Build for multiple platforms:**
```bash
# Build and push multi-arch image
docker buildx build \
  --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t myrepo/myapp:1.0 \
  --push \
  .
```

**How it works:**
- For native platforms: builds directly
- For foreign architectures: uses QEMU emulation (slower but functional)
- Pushes a **manifest list** to the registry — one tag points to multiple architecture-specific images
- When you `docker pull myapp:1.0`, Docker automatically pulls the right arch

**Verify multi-arch manifest:**
```bash
docker buildx imagetools inspect myrepo/myapp:1.0
```

---

#### Q57. How do you use build secrets in BuildKit without leaking them into image layers? `HIGH`

**Answer:**

Without BuildKit, developers often leak secrets into images:
```dockerfile
# BAD — token is baked into the image layer permanently
RUN curl -H "Authorization: $TOKEN" https://api.example.com/download
```

Even if you delete it in a later `RUN`, the layer still contains the secret.

**BuildKit secret mounts — the correct approach:**

```dockerfile
# Dockerfile
RUN --mount=type=secret,id=mytoken \
    TOKEN=$(cat /run/secrets/mytoken) \
    && curl -H "Authorization: Bearer $TOKEN" https://api.example.com/download
```

```bash
# Build command — secret is passed but never stored in any layer
docker buildx build \
  --secret id=mytoken,src=./mytoken.txt \
  .

# Or from an environment variable
docker buildx build \
  --secret id=mytoken,env=MY_TOKEN \
  .
```

**SSH forwarding (for private Git repos):**
```dockerfile
RUN --mount=type=ssh \
    git clone git@github.com:private/repo.git
```

```bash
eval $(ssh-agent)
ssh-add ~/.ssh/id_rsa
docker buildx build --ssh default .
```

**Verification:** The secret is only available inside the `RUN` instruction's execution and is never written to any image layer.

---

#### Q58. What are Seccomp profiles and AppArmor in Docker security? `MEDIUM`

**Answer:**

Both are Linux kernel security mechanisms that restrict what a container process can do.

**Seccomp (Secure Computing Mode):**
- Filters which **system calls** a process is allowed to make
- Docker applies a default Seccomp profile that blocks ~44 dangerous syscalls (e.g., `ptrace`, `reboot`, `mount`)

```bash
# Use default Seccomp profile (applied automatically)
docker run myapp

# Disable Seccomp (NOT recommended)
docker run --security-opt seccomp=unconfined myapp

# Use a custom Seccomp profile
docker run --security-opt seccomp=custom-profile.json myapp
```

**AppArmor:**
- **Mandatory Access Control (MAC)** — restricts what files, capabilities, and network operations a process can access
- Docker applies the `docker-default` AppArmor profile by default on systems where AppArmor is enabled (Ubuntu, Debian)

```bash
# Use custom AppArmor profile
docker run --security-opt apparmor=custom-profile myapp

# Disable AppArmor (NOT recommended)
docker run --security-opt apparmor=unconfined myapp
```

**Combined with capability dropping:**
```bash
docker run \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  --security-opt seccomp=custom.json \
  myapp
```

---

#### Q59. How do you implement centralized logging for Docker containers in production? `HIGH`

**Answer:**

In production, containers are ephemeral and distributed. Centralized logging aggregates logs from all containers into a searchable, persistent store.

**Architecture patterns:**

**1. ELK/EFK Stack (most common):**
```
Containers → Fluentd/Filebeat → Elasticsearch → Kibana (UI)
```

Configure Docker to send to Fluentd:
```bash
docker run --log-driver fluentd \
  --log-opt fluentd-address=localhost:24224 \
  --log-opt tag="app.{{.Name}}" \
  myapp
```

**2. AWS CloudWatch:**
```bash
docker run --log-driver awslogs \
  --log-opt awslogs-region=us-east-1 \
  --log-opt awslogs-group=/app/production \
  --log-opt awslogs-stream=api \
  myapp
```

**3. Loki + Grafana (lightweight, Prometheus ecosystem):**
```
Containers → Promtail → Loki → Grafana
```

**4. Splunk:**
```bash
docker run --log-driver splunk \
  --log-opt splunk-token=<HEC-token> \
  --log-opt splunk-url=https://splunk:8088 \
  myapp
```

**Global config in `/etc/docker/daemon.json`:**
```json
{
  "log-driver": "fluentd",
  "log-opts": {
    "fluentd-address": "localhost:24224",
    "tag": "docker.{{.Name}}"
  }
}
```

---

#### Q60. How would you monitor Docker containers in a production environment? `HIGH`

**Answer:**

Production monitoring covers metrics, alerting, and visibility into container behavior.

**1. Docker built-in:**
```bash
docker stats                  # Live CPU, memory, network, I/O
docker events                 # Real-time event stream
docker inspect <container>    # Current state
```

**2. cAdvisor (Container Advisor by Google):**
- Exposes per-container resource metrics
- Integrates with Prometheus

```bash
docker run -d \
  --name cadvisor \
  -p 8080:8080 \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v /sys:/sys:ro \
  -v /var/lib/docker/:/var/lib/docker:ro \
  gcr.io/cadvisor/cadvisor:latest
```

**3. Prometheus + Grafana (standard stack):**
```
cAdvisor → Prometheus (scrapes metrics) → Grafana (dashboards)
```

**4. Datadog / New Relic / Dynatrace:**
- Agent runs as a container alongside your app
- Auto-discovers containers and collects metrics, traces, logs

**5. Key metrics to monitor:**
- Container CPU usage and throttling
- Memory usage vs limits (OOM events)
- Restart count (indicates crashes)
- Network in/out
- Disk I/O
- Container health status

**6. Alerting:**
- Alert on OOM kills, high restart rate, CPU throttling > 50%, unhealthy status

---

#### Q61. Describe a CI/CD pipeline that builds, tests, and pushes a Docker image. `HIGH`

**Answer:**

**Example: GitHub Actions pipeline**

```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-test-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build image for testing
        uses: docker/build-push-action@v5
        with:
          context: .
          load: true
          tags: myapp:test
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Run tests inside container
        run: docker run --rm myapp:test npm test

      - name: Run security scan
        run: docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:test

      - name: Build and push production image
        if: github.ref == 'refs/heads/main'
        uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: |
            myrepo/myapp:latest
            myrepo/myapp:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

---

#### Q62. How do you cache Docker layers in a CI pipeline to speed up builds? `HIGH`

**Answer:**

CI runners start fresh every run, so without caching, Docker rebuilds all layers from scratch.

**1. GitHub Actions Cache (type=gha):**
```yaml
- uses: docker/build-push-action@v5
  with:
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

**2. Registry cache (inline cache):**
```bash
# Build with cache export
docker buildx build \
  --cache-from type=registry,ref=myrepo/myapp:cache \
  --cache-to type=registry,ref=myrepo/myapp:cache,mode=max \
  -t myrepo/myapp:latest \
  --push .
```

**3. Docker Hub cache image:**
```yaml
- name: Pull cache image
  run: docker pull myrepo/myapp:cache || true

- name: Build with cache
  run: |
    docker build \
      --cache-from myrepo/myapp:cache \
      -t myrepo/myapp:latest \
      -t myrepo/myapp:cache .

- name: Push cache image
  run: docker push myrepo/myapp:cache
```

**4. Optimize Dockerfile for CI caching:**
- Copy dependency files (`package.json`, `requirements.txt`) and install before copying source code
- This preserves the dependency install layer across builds when only source code changes

---

#### Q63. What are distroless images? When should you use them? `MEDIUM`

**Answer:**

**Distroless images** (from Google) contain only your application and its runtime dependencies — no shell, no package manager, no OS utilities like `bash`, `ls`, `curl`.

**Standard vs Distroless:**
```
ubuntu:22.04      → ~80MB, has bash, apt, curl, etc.
node:20-alpine    → ~50MB, has sh, apk
gcr.io/distroless/nodejs20-debian12 → ~30MB, no shell
```

**Example Dockerfile:**
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

FROM gcr.io/distroless/nodejs20-debian12
WORKDIR /app
COPY --from=builder /app .
CMD ["server.js"]
```

**When to use:**
- Production workloads where security is paramount
- When you want to minimize attack surface (no shell = attacker can't get an interactive shell)
- Compliance environments requiring minimal base images

**When NOT to use:**
- Development (you need shell access for debugging)
- Applications requiring dynamic package installation at runtime

**Debugging distroless containers (no shell!):**
```bash
# Use a debug variant
FROM gcr.io/distroless/nodejs20-debian12:debug  # includes busybox shell

# Or use ephemeral debug containers (Kubernetes feature)
kubectl debug -it mypod --image=busybox --target=mycontainer
```

---

#### Q64. Explain the difference between `docker service` and `docker container` commands. `MEDIUM`

**Answer:**

| Feature | `docker container` | `docker service` |
|---|---|---|
| Context | Single container on local host | Service across a Swarm cluster |
| Requires | Docker engine | Docker Swarm mode enabled |
| Replicas | 1 (a single container) | 1 to N replicas across nodes |
| Self-healing | No | Yes (Swarm reschedules failed tasks) |
| Rolling updates | No | Yes (`--update-parallelism`) |
| Load balancing | No | Yes (routing mesh or VIP) |
| Use case | Local dev, one-off tasks | Production clustered workloads |

```bash
# docker container — single container
docker container run -d -p 80:80 nginx
docker container ls
docker container stop <id>

# docker service — Swarm service (replicated across cluster)
docker service create --name web --replicas 3 -p 80:80 nginx
docker service ls
docker service scale web=5
docker service update --image nginx:1.26 web
docker service rm web
```

**In Swarm mode:** Even on a single-node swarm, use `docker service` to get self-healing, rolling update, and scaling capabilities.

---

#### Q65. How do you manage Docker contexts to switch between local and remote Docker hosts? `LOW`

**Answer:**

Docker contexts let you manage and switch between multiple Docker endpoints (local, remote, or cloud) without changing environment variables or SSH tunnels manually.

```bash
# List all contexts
docker context ls

# Create a context for a remote host (over SSH)
docker context create remote-server \
  --docker "host=ssh://user@remote-host.example.com"

# Create a context for a remote host via TCP (TLS required)
docker context create remote-tls \
  --docker "host=tcp://remote:2376,ca=/path/ca.pem,cert=/path/cert.pem,key=/path/key.pem"

# Switch to a context
docker context use remote-server

# Run commands against the remote host
docker ps        # Lists containers on remote-server
docker build .   # Builds on remote-server

# Switch back to local
docker context use default

# Remove a context
docker context rm remote-server

# Use a context for a single command without switching
docker --context remote-server ps
```

**Docker Desktop** manages contexts for Kubernetes and Docker Desktop endpoints automatically.

---

#### Q66. What is a Software Bill of Materials (SBOM) and how does Docker Scout help? `MEDIUM`

**Answer:**

An **SBOM (Software Bill of Materials)** is a complete inventory of all software components, libraries, and dependencies inside a container image — including their versions and licenses.

**Why it matters:**
- When a vulnerability like Log4Shell is discovered, you need to know which of your images contain it
- Regulatory compliance (US Executive Order 14028 requires SBOMs for federal software)
- License compliance auditing

**Generate SBOM with Docker Scout:**
```bash
# Generate SBOM for a local image
docker scout sbom myapp:latest

# Output as SPDX JSON
docker scout sbom --format spdx myapp:latest > sbom.spdx.json

# Output as CycloneDX JSON
docker scout sbom --format cyclonedx myapp:latest > sbom.cyclonedx.json

# Scan for vulnerabilities (uses the SBOM internally)
docker scout cves myapp:latest
```

**Generate SBOM with Syft (open source):**
```bash
syft myapp:latest -o spdx-json > sbom.json
```

**Attest SBOM to an image (provenance):**
```bash
docker buildx build \
  --sbom=true \
  --provenance=true \
  -t myrepo/myapp:1.0 \
  --push .
```

---

#### Q67. How do you tune a JVM-based application running inside a Docker container? `MEDIUM`

**Answer:**

Old JVMs (pre-Java 8u191) couldn't detect container resource limits — they used host machine memory/CPU, causing OOM kills and poor GC behavior.

**Problem:**
```bash
# Container limited to 512MB, but JVM sees 16GB (host RAM)
# JVM allocates 4GB heap → OOM kill
docker run -m 512m openjdk:8 java -jar app.jar
```

**Modern JVM (Java 11+) — container-aware by default:**
```dockerfile
FROM eclipse-temurin:21-jre-alpine

# JVM automatically uses container limits
CMD ["java", "-jar", "app.jar"]
```

**Explicit heap tuning:**
```dockerfile
# Set max heap to 75% of container memory limit
CMD ["java", \
     "-XX:MaxRAMPercentage=75.0", \
     "-XX:InitialRAMPercentage=50.0", \
     "-jar", "app.jar"]
```

**Additional tuning flags:**
```bash
-XX:+UseContainerSupport          # Enable container awareness (default in Java 11+)
-XX:ActiveProcessorCount=2        # Override CPU core count for thread pools
-XX:+UseG1GC                      # Use G1 garbage collector (good for containers)
-XX:+ExitOnOutOfMemoryError       # Crash fast on OOM (let orchestrator restart)
-XX:+HeapDumpOnOutOfMemoryError   # Capture heap dump for analysis
-Xlog:gc*                         # Enable GC logging
```

**Rule:** Always set memory limits on the container AND tune `-XX:MaxRAMPercentage` to leave room for off-heap memory (threads, metaspace, direct buffers).

---

#### Q68. Explain the `--read-only` flag. What additional configuration is typically needed? `MEDIUM`

**Answer:**

`--read-only` mounts the container's **root filesystem as read-only**. The application cannot write to any part of the container filesystem, drastically reducing the attack surface (no writing malware, no modifying application binaries).

```bash
docker run --read-only myapp
```

**Problem:** Most applications need to write somewhere — temp files, logs, PID files, caches.

**Solution — selectively allow writes with tmpfs or volumes:**
```bash
docker run \
  --read-only \
  --tmpfs /tmp:rw,size=64m \          # In-memory writable /tmp
  --tmpfs /var/run:rw,size=8m \       # PID files
  -v logs:/app/logs \                  # Named volume for persistent logs
  myapp
```

**In Docker Compose:**
```yaml
services:
  api:
    image: myapi
    read_only: true
    tmpfs:
      - /tmp:size=64m
      - /var/run:size=8m
    volumes:
      - logs:/app/logs

volumes:
  logs:
```

**Benefits:**
- Prevents in-container file modifications (malware, backdoors)
- Prevents log file accumulation that exhausts container filesystem
- Compliance with security benchmarks (CIS Docker Benchmark)

---

#### Q69. How do you handle secrets rotation in a containerized production environment? `HIGH`

**Answer:**

Secrets rotation is the practice of periodically changing credentials (passwords, API keys) and updating all services using them without downtime.

**Docker Swarm secrets rotation:**
```bash
# Create new version of secret
echo "new_password" | docker secret create db_password_v2 -

# Update service to use new secret version
docker service update \
  --secret-rm db_password_v1 \
  --secret-add source=db_password_v2,target=db_password \
  api

# Remove old secret after service has fully updated
docker secret rm db_password_v1
```

**Kubernetes approach:**
- Update the `Secret` object → restart pods to pick up new values
- Use `ExternalSecrets Operator` with Vault/AWS Secrets Manager for automatic rotation

**HashiCorp Vault (gold standard):**
```bash
# Vault issues short-lived dynamic credentials
# Containers authenticate to Vault and get credentials with TTL
# On TTL expiry, Vault revokes and issues new credentials
```

**AWS Secrets Manager + ECS:**
- Define secrets in ECS task definition referencing Secrets Manager ARN
- On task restart, fresh secret value is injected

**Application-level rotation:**
1. Keep old and new secrets valid simultaneously during rotation window
2. Deploy new containers referencing new secret
3. Old containers drain traffic
4. Revoke old secret

**Key principle:** Never hard-code secrets. Use dynamic credentials with short TTLs wherever possible.

---

#### Q70. How does Kubernetes differ from Docker Swarm in terms of scheduling and self-healing? `HIGH`

**Answer:**

| Feature | Docker Swarm | Kubernetes |
|---|---|---|
| Setup complexity | Simple (built into Docker) | Complex (many components) |
| Learning curve | Low | High |
| Scheduling | Spread by default (simple) | Rich scheduling (nodeAffinity, taints/tolerations, resource requests) |
| Self-healing | Restarts failed tasks | Restarts pods, reschedules on node failure, liveness/readiness probes |
| Auto-scaling | Manual or external | HPA (Horizontal Pod Autoscaler), VPA, KEDA |
| Rolling updates | Built-in | Built-in with strategies (RollingUpdate, Recreate) |
| Storage | Volumes, named volumes | PV, PVC, StorageClass (dynamic provisioning) |
| Networking | Routing mesh, overlay | CNI plugins (Calico, Cilium), NetworkPolicies |
| Ecosystem | Limited | Massive (Helm, Istio, ArgoCD, Prometheus, etc.) |
| Suitable for | Small-medium clusters, simple apps | Large-scale production, complex microservices |

**Scheduling difference:**
- Swarm: Spreads tasks evenly, binpacks by resource availability (simple)
- Kubernetes: Multi-factor scheduling — resource requests/limits, affinity rules, pod priority, taints/tolerations, topology spread constraints

**Self-healing difference:**
- Swarm: If a task (container) fails, Swarm creates a replacement task
- Kubernetes: Liveness probes restart unhealthy containers; readiness probes remove them from load balancer; on node failure, pods are rescheduled to healthy nodes

---

#### Q71. What is an init container pattern and how is it implemented in Docker Compose? `MEDIUM`

**Answer:**

An **init container** is a container that runs to completion **before** the main application container starts. It's used for:
- Running database migrations
- Waiting for a dependency to be ready
- Seeding initial data
- Pre-configuring config files

**In Kubernetes** this is a native feature (`initContainers:`).

**In Docker Compose** — simulate with `depends_on` + `service_completed_successfully`:

```yaml
services:
  migrate:
    image: myapp
    command: python manage.py migrate
    depends_on:
      db:
        condition: service_healthy

  api:
    image: myapp
    command: python manage.py runserver 0.0.0.0:8000
    depends_on:
      migrate:
        condition: service_completed_successfully
      db:
        condition: service_healthy

  db:
    image: postgres:16
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5
```

In this pattern:
1. `db` starts and becomes healthy
2. `migrate` runs migrations and exits with code 0
3. `api` starts only after `migrate` completes successfully

---

#### Q72. How would you debug a container that exits immediately after starting? `HIGH`

**Answer:**

**Step 1: Check exit code and logs**
```bash
# See exit code
docker ps -a

# Check logs (even after exit)
docker logs <container_id>
```

**Step 2: Override the entrypoint to get a shell**
```bash
docker run -it --entrypoint sh myimage
# Or
docker run -it --entrypoint bash myimage

# Now explore interactively
ls /app
env
cat /app/config.json
```

**Step 3: Override command to keep container alive**
```bash
docker run -it myimage tail -f /dev/null
# Then exec into it
docker exec -it <container> sh
```

**Step 4: Add verbose output**
```bash
docker run -e LOG_LEVEL=debug myimage
```

**Step 5: Inspect the image**
```bash
# See image config, entrypoint, cmd, env
docker inspect myimage

# See image history (all layers and commands)
docker history myimage
```

**Common causes of immediate exits:**
- Application crashes on startup (missing env var, bad config)
- Missing dependency or file not found
- Port already in use
- CMD process exits immediately (e.g., `CMD echo hello` — exits after printing)
- Wrong file permissions
- Missing `WORKDIR` causing file not found errors

---

#### Q73. What is image promotion strategy in a multi-environment pipeline? `HIGH`

**Answer:**

**Image promotion** means moving the same immutable image through environments (dev → staging → prod) rather than rebuilding it for each environment. This guarantees what you tested is exactly what runs in production.

**Anti-pattern (rebuild per environment):**
```
dev build → dev test → staging rebuild → staging test → prod rebuild → deploy
```
Rebuilds can introduce differences (different dependency versions, config).

**Correct approach — promote the same image:**
```
build once → tag:sha → test in dev → promote to staging → promote to prod
```

**Implementation:**
```bash
# 1. Build and tag with git SHA (immutable)
SHA=$(git rev-parse --short HEAD)
docker build -t myrepo/myapp:$SHA .
docker push myrepo/myapp:$SHA

# 2. Deploy to dev (test with SHA tag)
kubectl set image deployment/api api=myrepo/myapp:$SHA

# 3. After dev tests pass, tag as staging
docker buildx imagetools create \
  --tag myrepo/myapp:staging \
  myrepo/myapp:$SHA

# 4. After staging tests pass, tag as production release
docker buildx imagetools create \
  --tag myrepo/myapp:v1.2.3 \
  myrepo/myapp:$SHA

# 5. Deploy SHA to prod
kubectl set image deployment/api api=myrepo/myapp:$SHA
```

**Environment-specific config** goes in `ConfigMaps`/`Secrets`/env vars — never baked into the image.

---

#### Q74. How do you enforce image signing and only allow trusted images to run in production? `MEDIUM`

**Answer:**

**Layer 1: Docker Content Trust (DCT)**
```bash
export DOCKER_CONTENT_TRUST=1
# Prevents pulling/running unsigned images
```

**Layer 2: Cosign + OCI Attestations (modern standard)**
```bash
# Sign image with cosign (keyless via OIDC)
cosign sign --key cosign.key myrepo/myapp:1.0

# Verify before use
cosign verify --key cosign.pub myrepo/myapp:1.0
```

**Layer 3: Kubernetes Admission Controllers (for K8s environments)**

Using **Kyverno:**
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signature
spec:
  rules:
    - name: check-image-signature
      match:
        resources:
          kinds: [Pod]
      verifyImages:
        - image: "myrepo/*"
          key: |-
            -----BEGIN PUBLIC KEY-----
            <cosign public key>
            -----END PUBLIC KEY-----
```

**Layer 4: Private registry with access control**
- Only allow CI pipeline to push images
- Developers pull only, cannot push to production repos
- AWS ECR: IAM policies restrict push access
- Harbor: RBAC roles

**Layer 5: Image scanning gate in CI**
```bash
# Fail CI pipeline if HIGH/CRITICAL vulnerabilities found
trivy image --exit-code 1 --severity HIGH,CRITICAL myrepo/myapp:1.0
```

---

#### Q75. What are the trade-offs between fat base image vs. alpine vs. distroless? `HIGH`

**Answer:**

| | Fat Image (ubuntu/debian) | Alpine | Distroless |
|---|---|---|---|
| Size | 100–500MB | 5–50MB | 2–30MB |
| Shell | Yes (bash) | Yes (sh) | No |
| Package manager | apt/yum | apk | None |
| Debug ease | Easy | Moderate | Hard |
| Security surface | Large | Small | Minimal |
| Compatibility | Best (glibc) | musl libc (can break apps) | Good (uses Debian base) |
| Production suitability | Low | Medium | High |
| Build complexity | Low | Low | High (multi-stage required) |

**Fat images (ubuntu:22.04, debian:bookworm):**
- Best compatibility (glibc, system libraries)
- Easy to debug
- Large attack surface, large size
- Use when: compatibility is critical, development environments

**Alpine:**
- Very small, uses musl libc instead of glibc
- Some binaries compiled against glibc fail or behave differently
- Good for interpreted languages (Python, Node.js) with some caveats
- Use when: size matters, app is compatible with musl

**Distroless:**
- No shell, no package manager — hardest to attack
- Requires multi-stage builds
- Cannot exec into container for debugging (use `:debug` variant or ephemeral containers)
- Use when: production security is paramount, compliance requirements

**Practical recommendation:**
```
Development    → fat image (easy debugging)
CI/Testing     → alpine or slim (fast pulls)
Production     → distroless (minimal attack surface)
```

---

## Quick Reference: Priority Legend

| Priority | Meaning |
|----------|---------|
| **High** | Almost certainly asked in interviews; must know deeply |
| **Medium** | Commonly asked; good to know with working examples |
| **Low** | Occasionally asked; awareness-level understanding sufficient |
