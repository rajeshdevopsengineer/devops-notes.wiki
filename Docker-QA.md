Here are the **answers** to your first **10 Docker interview questions**, with clear explanations and examples:

---

### **1. What is Docker and why is it used?**

**Answer:**
Docker is an **open-source containerization platform** that allows developers to **build, package, and run applications** in lightweight, portable containers.
It ensures that software runs consistently across different environments — from a developer’s laptop to production servers.

**Key Benefits:**

* **Portability:** “Works on my machine” issues are eliminated.
* **Isolation:** Each container runs independently.
* **Efficiency:** Containers share the same OS kernel, making them lightweight.
* **Scalability:** Easily scale applications up or down.

**Example:**
You can run a Node.js application inside a Docker container with all dependencies, making it deployable anywhere without worrying about version conflicts.

---

### **2. Explain the difference between Docker and Virtual Machines.**

| Feature          | **Docker (Container)**                | **Virtual Machine (VM)**          |
| ---------------- | ------------------------------------- | --------------------------------- |
| **OS Layer**     | Shares the host OS kernel             | Has a separate guest OS           |
| **Size**         | Lightweight (MBs)                     | Heavyweight (GBs)                 |
| **Startup Time** | Seconds                               | Minutes                           |
| **Performance**  | Near-native                           | Slower due to hypervisor overhead |
| **Isolation**    | Process-level                         | Hardware-level                    |
| **Use Case**     | Microservices, CI/CD, app portability | Full OS virtualization            |

**Example:**

* Docker: Runs multiple microservices on a single host efficiently.
* VM: Suitable for running multiple different OS instances.

---

### **3. What are Docker containers?**

**Answer:**
A **Docker container** is a **runtime instance of a Docker image** — an isolated environment that contains everything an application needs to run (code, libraries, dependencies).

**Key points:**

* Containers are **ephemeral** (can be stopped, deleted, recreated easily).
* They run on the same OS kernel as the host.
* They provide **consistent runtime environments**.

**Example:**
Running a Python app:

```bash
docker run python:3.9 python app.py
```

This command runs your Python application in an isolated container.

---

### **4. What is Docker Engine?**

**Answer:**
Docker Engine is the **core component** that runs and manages Docker containers.
It is a **client-server application** consisting of:

1. **Docker Daemon (`dockerd`)** – runs in the background and manages containers, images, networks, and volumes.
2. **Docker CLI** – command-line interface to interact with Docker.
3. **REST API** – used for communication between the CLI and the daemon.

**Example:**
When you run:

```bash
docker run nginx
```

The CLI sends the command to the Docker Engine, which downloads the NGINX image and starts a container.

---

### **5. What is the role of the Docker daemon?**

**Answer:**
The **Docker daemon (`dockerd`)** is a background process responsible for:

* Building and managing Docker images.
* Creating, running, and stopping containers.
* Managing networks and storage volumes.
* Listening for Docker API requests.

**Example:**
When you execute `docker build .`, the CLI sends a build request to the **daemon**, which processes the Dockerfile and builds the image.

---

### **6. What is the Docker CLI?**

**Answer:**
The **Docker Command-Line Interface (CLI)** allows users to interact with Docker Daemon using simple commands.

**Common Commands:**

* `docker run` – create and start a container
* `docker ps` – list running containers
* `docker images` – list images
* `docker build` – build an image from a Dockerfile
* `docker stop` – stop a running container

**Example:**

```bash
docker run -d -p 8080:80 nginx
```

This runs an NGINX container in detached mode and maps port 80 inside the container to port 8080 on the host.

---

### **7. What is a Docker image?**

**Answer:**
A **Docker image** is a **read-only template** used to create containers.
It contains the **application code**, **runtime**, **libraries**, and **configuration files**.

**Key points:**

* Images are **built from Dockerfiles**.
* They are **layered**, allowing reusability and fast builds.
* Stored locally or in registries like Docker Hub.

**Example:**
The official Ubuntu image:

```bash
docker pull ubuntu
docker run -it ubuntu bash
```

---

### **8. What is a Dockerfile?**

**Answer:**
A **Dockerfile** is a **text file containing a series of instructions** to build a Docker image.

**Example Dockerfile:**

```Dockerfile
FROM python:3.9
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

**Explanation:**

* `FROM`: base image
* `WORKDIR`: working directory
* `COPY`: copy source code
* `RUN`: execute commands during build
* `CMD`: command to run when container starts

To build:

```bash
docker build -t myapp .
```

---

### **9. What is Docker Hub?**

**Answer:**
**Docker Hub** is a **cloud-based container registry** provided by Docker to **store, share, and distribute Docker images**.

**Features:**

* Public and private repositories.
* Integration with GitHub for automated builds.
* Pull official and community images.

**Example:**
You can pull an official MySQL image from Docker Hub:

```bash
docker pull mysql:8
```

---

### **10. How do you pull an image from Docker Hub?**

**Answer:**
Use the `docker pull` command followed by the image name (and optional tag).

**Syntax:**

```bash
docker pull <repository>:<tag>
```

**Example:**

```bash
docker pull nginx:latest
```

* If no tag is specified, Docker pulls the **latest** tag by default.
* The image is downloaded and stored locally for use.

---

Here are the **next 10 Docker interview questions (Q11–Q20)** with detailed, practical answers and examples — focused on **container lifecycle management and commands** 👇

---

### **11. How do you list all Docker containers?**

**Answer:**
You can list running or all containers using the `docker ps` command.

**Commands:**

* **List running containers:**

  ```bash
  docker ps
  ```
* **List all containers (including stopped ones):**

  ```bash
  docker ps -a
  ```

**Example Output:**

```
CONTAINER ID   IMAGE     COMMAND                  STATUS
2d4e1fbdc5b1   nginx     "/docker-entrypoint.…"   Up 2 minutes
b3d2e8cc6df7   ubuntu    "/bin/bash"              Exited (0) 3 days ago
```

**Tip:**
You can add `-q` to list only container IDs:

```bash
docker ps -aq
```

---

### **12. How do you stop a running container?**

**Answer:**
Use the `docker stop` command followed by the container ID or name.

**Syntax:**

```bash
docker stop <container_id_or_name>
```

**Example:**

```bash
docker stop nginx_container
```

**Note:**

* Gracefully stops the container by sending a **SIGTERM** signal.
* Use `docker kill` to force stop immediately (sends **SIGKILL**).

---

### **13. How do you remove a container?**

**Answer:**
Use the `docker rm` command to delete a stopped container.

**Syntax:**

```bash
docker rm <container_id_or_name>
```

**Example:**

```bash
docker rm myapp_container
```

**To remove all stopped containers:**

```bash
docker container prune
```

(or)

```bash
docker rm $(docker ps -aq)
```
⚠️ **Tip:**
You must stop a container before removing it, unless you use the `-f` (force) flag:

```bash
docker rm -f <container_id>
```

---

### **14. How do you list all Docker images?**

**Answer:**
Use the `docker images` or `docker image ls` command.

**Example:**

```bash
docker images
```

**Output Example:**

```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        latest    4bb46517cac3   2 days ago     142MB
ubuntu       20.04     f643c72bc252   3 weeks ago    72.8MB
```

**Show all intermediate images:**

```bash
docker images -a
```

---

### **15. How do you remove a Docker image?**

**Answer:**
Use the `docker rmi` command to delete an image.

**Syntax:**

```bash
docker rmi <image_id_or_name>
```

**Example:**

```bash
docker rmi nginx:latest
```

**Remove all unused images:**

```bash
docker image prune
```

**Remove all images (used + unused):**

```bash
docker rmi $(docker images -q)
```

⚠️ **Note:**
An image cannot be deleted if a container is using it — stop and remove the container first.

---

### **16. How do you rename a Docker container?**

**Answer:**
Use the `docker rename` command.

**Syntax:**

```bash
docker rename <old_name> <new_name>
```

**Example:**

```bash
docker rename webapp_container frontend_app
```

Now you can use the new name to manage the container:

```bash
docker stop frontend_app
```

---

### **17. How do you run a container in detached mode?**

**Answer:**
Detached mode (`-d`) runs the container in the background.

**Syntax:**

```bash
docker run -d <image_name>
```

**Example:**

```bash
docker run -d -p 8080:80 nginx
```

**Explanation:**

* `-d` → detached mode
* `-p 8080:80` → maps port 80 in the container to 8080 on the host

To see if it’s running:

```bash
docker ps
```

---

### **18. How do you attach to a running container?**

**Answer:**
You can attach to a container’s STDIN/STDOUT stream using `docker attach`.

**Syntax:**

```bash
docker attach <container_id_or_name>
```

**Example:**

```bash
docker attach ubuntu_container
```

**Tip:**
To detach without stopping the container:

* Press **Ctrl + P + Q**

**Alternative (safer):**
Use `docker exec -it` to run a shell inside the container:

```bash
docker exec -it ubuntu_container bash
```

---

### **19. How do you check logs of a container?**

**Answer:**
Use the `docker logs` command.

**Syntax:**

```bash
docker logs <container_id_or_name>
```

**Examples:**

* View logs of a container:

  ```bash
  docker logs myapp
  ```
* Stream logs in real-time (like `tail -f`):

  ```bash
  docker logs -f myapp
  ```
* Show last 50 lines:

  ```bash
  docker logs --tail 50 myapp
  ```

---

### **20. What is the difference between `docker run` and `docker start`?**

| **Feature**                | **docker run**                                   | **docker start**                       |
| -------------------------- | ------------------------------------------------ | -------------------------------------- |
| **Purpose**                | Creates and starts a new container from an image | Restarts an existing stopped container |
| **Creates container?**     | Yes                                              | No                                     |
| **New process each time?** | Always new                                       | Uses existing container                |
| **Example**                | `docker run -d nginx`                            | `docker start nginx_container`         |
| **When used**              | When you want a new instance                     | When you want to reuse an old one      |

**Example:**

```bash
docker run --name test_nginx -d nginx
docker stop test_nginx
docker start test_nginx
```	

The second command restarts the same container, preserving previous data.

---

Perfect 👍 Let’s continue with **Docker Networking — Questions 21 to 30**, explained with **clear definitions, commands, and real-world examples**.

---

### **21. What is the default Docker network driver?**

**Answer:**
The **default Docker network driver** is the **bridge** driver.

When you run a container without specifying a network, it automatically connects to the **default “bridge” network** created by Docker (`bridge` network named **bridge**).

**Example:**

```bash
docker run -d nginx
```

This command attaches the container to the default **bridge** network.

**View the default network:**

```bash
docker network ls
```

Output:

```
NETWORK ID     NAME      DRIVER    SCOPE
b2c5d63e5c2a   bridge    bridge    local
```

---

### **22. What are the types of Docker networks?**

**Answer:**
Docker supports several built-in network drivers:

| **Network Type** | **Driver**     | **Description**                                                        |
| ---------------- | -------------- | ---------------------------------------------------------------------- |
| **bridge**       | bridge         | Default network for standalone containers on a single host.            |
| **host**         | host           | Removes network isolation and uses the host’s network directly.        |
| **none**         | null           | Disables networking for the container.                                 |
| **overlay**      | overlay        | Enables multi-host communication across Swarm or Docker cluster.       |
| **macvlan**      | macvlan        | Assigns a MAC address and appears as a physical device on the network. |
| **custom**       | bridge/overlay | User-defined bridge or overlay networks for container grouping.        |

**Command to list all networks:**

```bash
docker network ls
```

---

### **23. How do you create a custom Docker network?**

**Answer:**
Use the `docker network create` command.

**Syntax:**

```bash
docker network create <network_name>
```

**Example:**

```bash
docker network create my_custom_network
```

**Verify:**

```bash
docker network ls
```

**Specify a driver (optional):**

```bash
docker network create --driver bridge my_bridge_network
```

---

### **24. How do you connect a container to a specific network?**

**Answer:**
There are two ways to attach a container to a network:

1. **During container creation:**

   ```bash
   docker run -d --name webapp --network my_custom_network nginx
   ```

2. **After container creation:**

   ```bash
   docker network connect my_custom_network webapp
   ```

To disconnect:

```bash
docker network disconnect my_custom_network webapp
```

**Use case:**
Connect a backend API and frontend app to the same network for internal communication.

---

### **25. What is bridge networking in Docker?**

**Answer:**
**Bridge networking** is the **default network mode** where Docker creates a private internal network on the host.

* Containers on the **same bridge network** can communicate via container names.
* External access is provided through **port mapping (`-p`)**.

**Example:**

```bash
docker run -d --name app1 --network bridge nginx
docker run -d --name app2 --network bridge ubuntu sleep infinity
```

**Ping test:**

```bash
docker exec app2 ping app1
```

**Use case:**
Used for connecting containers on a single Docker host.

---

### **26. What is host networking in Docker?**

**Answer:**
In **host networking**, the container shares the host’s **network stack** directly.

**Features:**

* No network isolation between container and host.
* Faster performance since no NAT (network address translation).
* Useful for applications that need direct host access (e.g., monitoring agents, firewalls).

**Example:**

```bash
docker run -d --network host nginx
```

**Behavior:**

* The container uses the host’s IP.
* If you open port 80 on the host, the NGINX server will be directly accessible.

---

### **27. What is the none network in Docker?**

**Answer:**
The **none** network disables all network connectivity for a container.

**Example:**

```bash
docker run -d --network none alpine sleep infinity
```

**Behavior:**

* No access to external network or other containers.
* Used for **security or isolated batch jobs** where no networking is needed.

To verify:

```bash
docker inspect <container_id> | grep "IPAddress"
```

It will return `null`.

---

### **28. What is an overlay network?**

**Answer:**
An **overlay network** connects multiple Docker hosts (nodes) in a **Swarm or cluster environment**.
It uses **VXLAN encapsulation** to allow containers on different hosts to communicate securely.

**Key features:**

* Works across multiple physical/virtual machines.
* Enables **multi-host container communication**.
* Often used in **Docker Swarm** and **Kubernetes (CNI plugins)**.

**Example:**

```bash
docker network create -d overlay my_overlay_net
```

**Use case:**
Used in distributed applications like microservices running across several nodes.

---

### **29. How do you inspect Docker network details?**

**Answer:**
Use the `docker network inspect` command to view detailed network configuration.

**Syntax:**

```bash
docker network inspect <network_name>
```

**Example:**

```bash
docker network inspect bridge
```

**Output (trimmed):**

```json
[
  {
    "Name": "bridge",
    "Driver": "bridge",
    "Containers": {
      "2d4e1fbdc5b1": {
        "Name": "nginx",
        "IPv4Address": "172.17.0.2/16"
      }
    }
  }
]
```

**You can view:**

* Connected containers
* Subnets
* IP addresses
* Gateway configuration

---

### **30. How do containers communicate in a user-defined network?**

**Answer:**
In a **user-defined bridge network**, Docker creates a built-in DNS service that allows containers to communicate **using container names** instead of IP addresses.

**Example:**

```bash
docker network create mynet
docker run -d --name db --network mynet mysql
docker run -d --name web --network mynet nginx
```

Inside `web` container:

```bash
ping db
```

Excellent ✅ — Now we’ll move into **Docker Volumes & Data Persistence (Q31–Q40)** — one of the most important topics for **DevOps & Cloud Engineer interviews**.
These questions will cover **volume types, data sharing, backup strategies, and persistent storage management** with examples.

---

### **31. What is a Docker volume?**

**Answer:**
A **Docker volume** is a **persistent storage mechanism** used to store and share data between containers or between a container and the host system.

**Key features:**

* Managed by Docker (stored under `/var/lib/docker/volumes/`)
* Independent of the container lifecycle
* Can be shared among multiple containers

**Example:**

```bash
docker volume create mydata
docker run -d -v mydata:/app/data nginx
```

Even if the container is deleted, data in `mydata` persists.

---

### **32. Why are Docker volumes used?**

**Answer:**
Docker volumes are used for:

1. **Data persistence:** Keep data even if a container is deleted.
2. **Data sharing:** Allow multiple containers to access the same data.
3. **Separation of concerns:** Keep app data separate from the container image.
4. **Performance:** Better than bind mounts, especially on Linux systems.
5. **Backup & migration:** Volumes can be backed up, restored, and moved.

**Example Use Case:**
A MySQL container storing its database files in a volume:

```bash
docker run -d -v mysql_data:/var/lib/mysql mysql:8
```

---

### **33. What are the types of Docker volumes?**

**Answer:**
There are **three main types** of Docker-managed storage:

| **Type**         | **Description**                                         | **Use Case**                                  |
| ---------------- | ------------------------------------------------------- | --------------------------------------------- |
| **Volumes**      | Managed by Docker, stored in `/var/lib/docker/volumes/` | Persistent data (e.g., databases, configs)    |
| **Bind Mounts**  | Maps a host directory to the container                  | Direct access to host files (e.g., local dev) |
| **tmpfs Mounts** | Stored in host memory (RAM) only                        | Temporary data (e.g., caching, secrets)       |

**Example commands:**

```bash
# Volume
docker run -v myvol:/data nginx

# Bind Mount
docker run -v /home/user/app:/app nginx

# tmpfs Mount
docker run --tmpfs /app/cache nginx
```

---

### **34. How do you create and list Docker volumes?**

**Answer:**
**Create a volume:**

```bash
docker volume create myvolume
```

**List all volumes:**

```bash
docker volume ls
```

**Example Output:**

```
DRIVER    VOLUME NAME
local     myvolume
local     mysql_data
```

**Inspect a specific volume:**

```bash
docker volume inspect myvolume
```

---

### **35. How do you mount a volume to a Docker container?**

**Answer:**
Use the `-v` or `--mount` option with `docker run`.

**Using `-v` (short syntax):**

```bash
docker run -d -v mydata:/usr/share/nginx/html nginx
```

**Using `--mount` (preferred for clarity):**

```bash
docker run -d --mount source=mydata,target=/usr/share/nginx/html nginx
```

**Check mounted volumes:**

```bash
docker inspect <container_id> | grep Mounts -A5
```

---

### **36. What is the difference between bind mounts and volumes?**

| **Feature**          | **Volumes**                 | **Bind Mounts**       |
| -------------------- | --------------------------- | --------------------- |
| **Managed by**       | Docker                      | Host system           |
| **Storage Location** | `/var/lib/docker/volumes/`  | Any path on host      |
| **Backup**           | Easy (via `docker volume`)  | Manual                |
| **Performance**      | Better, especially on Linux | Depends on host FS    |
| **Portability**      | More portable               | Path-dependent        |
| **Security**         | More isolated               | Full host access risk |

**Example:**

```bash
# Volume
docker run -v appdata:/data nginx

# Bind Mount
docker run -v /home/user/app:/data nginx
```

---

### **37. How do you share data between multiple containers?**

**Answer:**
You can share the same **volume** between multiple containers.

**Example:**

```bash
docker volume create shared_data
docker run -d --name app1 -v shared_data:/data nginx
docker run -d --name app2 -v shared_data:/data alpine sleep infinity
```

Both containers can read/write to `/data`:

```bash
docker exec app2 ls /data
```

**Use case:**
Multiple containers sharing config files or logs.

---

### **38. How do you backup and restore Docker volumes?**

**Answer:**

#### **Backup Volume**

You can use `tar` inside a temporary container:

```bash
docker run --rm -v mydata:/data -v $(pwd):/backup busybox tar czf /backup/mydata_backup.tar.gz -C /data .
```

✅ This creates a compressed backup file `mydata_backup.tar.gz`.

#### **Restore Volume**

```bash
docker run --rm -v mydata:/data -v $(pwd):/backup busybox tar xzf /backup/mydata_backup.tar.gz -C /data
```

**Use case:**
Useful for migrating volumes between servers or disaster recovery.

---

### **39. How do you remove a Docker volume?**

**Answer:**

**Remove a specific volume:**

```bash
docker volume rm mydata
```

**Remove all unused (dangling) volumes:**

```bash
docker volume prune
```

**Remove volume with container (using `--volumes`):**

```bash
docker rm -v mycontainer
```
⚠️ **Warning:** Removing volumes deletes all stored data — ensure you have backups if needed.

---

### **40. What happens to data when a container using a volume is deleted?**

**Answer:**
If a container using a **named volume** is deleted, the **data inside the volume remains** intact.

**Example:**

```bash
docker run -d --name web -v mydata:/app nginx
docker rm -f web
```

✅ Volume `mydata` still exists and can be reused:

```bash
docker run -d -v mydata:/app nginx
```

**However:**
If you used an **anonymous volume**, it’s automatically deleted when the container is removed unless explicitly retained.

**Check anonymous volumes:**

```bash
docker volume ls
```

---


Here are **Docker Interview Questions (Q41–Q50)** — focused on **Dockerfile and Image Build Process**, with detailed explanations and examples 👇

---

### **41. What is a Dockerfile used for?**

A **Dockerfile** is a text file that contains a set of **instructions** used to build a **Docker image** automatically.
It defines **how the image should be created**, including base image, dependencies, configurations, and the application itself.

**Example:**

```Dockerfile
FROM ubuntu:20.04
RUN apt-get update && apt-get install -y python3
COPY app.py /app/app.py
WORKDIR /app
CMD ["python3", "app.py"]
```

**Purpose:**

* Automates image creation
* Ensures consistency across environments
* Makes application deployment repeatable and version-controlled

---

### **42. What is the FROM instruction in Dockerfile?**

The **FROM** instruction sets the **base image** for subsequent instructions in the Dockerfile.
Every Dockerfile **must start** with a `FROM` instruction.

**Example:**

```Dockerfile
FROM ubuntu:20.04
```

**Key Points:**

* You can have **multiple FROM statements** to create **multi-stage builds**.
* Base images can be:

  * Official images (`alpine`, `ubuntu`, `node`)
  * Custom images from private/public registries.

---

### **43. What does the RUN command do?**

The **RUN** instruction executes commands **inside the image** at build time.
It’s used to **install packages**, **configure environments**, or **set up dependencies**.

**Example:**

```Dockerfile
RUN apt-get update && apt-get install -y nginx
```

**Note:**
Each `RUN` command creates a **new image layer**.
To optimize, combine multiple RUN commands using `&&` to reduce image layers.

---

### **44. What is the purpose of CMD?**

`CMD` specifies the **default command** to run when a container starts.

**Example:**

```Dockerfile
CMD ["python3", "app.py"]
```

**Behavior:**

* Only **one CMD** is allowed per Dockerfile (last one takes effect).
* It can be **overridden** at container run time:

  ```bash
  docker run myimage python3 other.py
  ```

---

### **45. What is the difference between CMD and ENTRYPOINT?**

| Feature       | CMD                                         | ENTRYPOINT                                     |
| ------------- | ------------------------------------------- | ---------------------------------------------- |
| Purpose       | Provides default command/arguments          | Defines the executable that always runs        |
| Overridable   | Fully overridden when user provides command | User input becomes **arguments** to ENTRYPOINT |
| Typical Usage | Default parameters                          | Fixed executable with user arguments           |

**Example:**

```Dockerfile
ENTRYPOINT ["python3"]
CMD ["app.py"]
```

Running:

```bash
docker run myimage test.py
```

→ Executes `python3 test.py`

---

### **46. What does the COPY command do?**

The **COPY** instruction copies **files or directories** from your **local filesystem** (build context) into the **image filesystem**.

**Syntax:**

```Dockerfile
COPY <src> <dest>
```

**Example:**

```Dockerfile
COPY ./app /usr/src/app
```

**Notes:**

* Works only with local files.
* Does **not** support URLs or automatic extraction.

---

### **47. What’s the use of ADD command?**

`ADD` is similar to `COPY` but has **extra capabilities**:

1. Can **copy from URLs**.
2. Automatically **extracts tar archives** (`.tar`, `.tar.gz`, etc.).

**Example:**

```Dockerfile
ADD https://example.com/file.tar.gz /tmp/
ADD app.tar.gz /usr/src/app/
```

---

### **48. What’s the difference between ADD and COPY?**

| Feature            | COPY                        | ADD                                      |
| ------------------ | --------------------------- | ---------------------------------------- |
| Source             | Local files only            | Local files + Remote URLs                |
| Archive extraction | No                          | Automatically extracts `.tar`, `.tar.gz` |
| Simplicity         | Recommended for static copy | More complex behavior                    |

**Best Practice:**
Use **COPY** for predictable behavior unless you specifically need `ADD` features.

---

### **49. What does the WORKDIR instruction do?**

`WORKDIR` sets the **working directory** inside the container for all subsequent instructions (`RUN`, `CMD`, `ENTRYPOINT`, etc.).

**Example:**

```Dockerfile
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
```

**Equivalent to:**

```bash
cd /app
```

If the directory doesn’t exist, Docker will create it automatically.

---

### **50. What does EXPOSE do in a Dockerfile?**

`EXPOSE` indicates which **network ports** the container will listen on at runtime.

**Example:**

```Dockerfile
EXPOSE 80
```

**Key Points:**

* It’s **informational only** — it doesn’t publish the port.
* To make the port accessible externally, use:

  ```bash
  docker run -p 8080:80 myimage
  ```
* Helps other developers understand which ports the app uses.

---

Nice — here are **Q51–Q60** (you actually asked 10 more items, I included the final disk-usage question as Q60). Short, practical answers + commands you’ll use daily.

---

### 51. How do you build a Docker image?

Use `docker build` in the directory with the `Dockerfile` (build context):

```bash
docker build -t myimage:latest .
```

`-t` tags the image (`name:tag`). `.` is the build context path (current directory). Use `--file` to specify a different Dockerfile.

---

### 52. How do you tag a Docker image?

Use `docker tag` to add/modify a tag for an existing image:

```bash
docker tag <image-id-or-name>:<oldtag> myrepo/myimage:1.0
```

Example:

```bash
docker tag myimage:latest myusername/myimage:1.0
```

---

### 53. How do you push an image to Docker Hub?

1. Login:

```bash
docker login
```

2. Tag (if not already) and push:

```bash
docker tag myimage:latest myusername/myimage:1.0
docker push myusername/myimage:1.0
```

For private registries, use the registry hostname in the tag (e.g., `registry.example.com/myimage:tag`).

---

### 54. How do you view container statistics?

Use `docker stats` for live resource usage (CPU, memory, network, I/O):

```bash
docker stats             # live for all running containers
docker stats <container> # live for a specific container
```

Add `--no-stream` for a single snapshot.

---

### 55. How do you restart a container?

Use `docker restart`:

```bash
docker restart <container-name-or-id>
```

You can also stop/start separately:

```bash
docker stop <container>
docker start <container>
```

---

### 56. What’s the command to remove all stopped containers?

Use `docker container prune` (interactive confirm) or remove stopped containers programmatically:

```bash
docker container prune    # prompts for confirmation
```

Or:

```bash
docker rm $(docker ps -aq -f status=exited)
```

---

### 57. How to remove all unused images?

Several options:

* Remove dangling images (untagged):

```bash
docker image prune
```

* Remove all unused images (not referenced by any container):

```bash
docker image prune -a
```

Be careful — `-a` deletes images not used by any container.

---

### 58. What’s the command to prune networks?

Remove unused networks:

```bash
docker network prune
```

This will remove networks not used by any containers (prompts for confirmation).

---

### 59. What does `docker system prune` do?

`docker system prune` cleans up **unused** Docker objects in one command:

```bash
docker system prune
```

By default it removes:

* stopped containers
* dangling images
* unused networks

Add `-a` to also remove **all unused images** (not just dangling) and `--volumes` to remove unused volumes:

```bash
docker system prune -a --volumes
```

**Warning:** `-a` and `--volumes` can delete data you might need. Use with care.

---

### 60. What command shows disk space usage by Docker?

Use:

```bash
docker system df
```

It displays Docker’s disk usage summary: images, containers, local volumes, build cache, plus size details per item. Combine with `--verbose` for per-image/container breakdown:

```bash
docker system df --verbose
```

---

Perfect — these **Q61–Q70** dive into Docker’s **architecture, image internals, and lightweight base image concepts** — the kind of technical depth DevOps/Cloud interviews love.

---

### **61. Explain the Docker architecture.**

Docker follows a **client-server architecture** with three main components:

**1. Docker Client:**

* CLI or API tool to interact with the Docker daemon.
* Commands like `docker build`, `docker run`, `docker ps` are sent to the daemon.

**2. Docker Daemon (`dockerd`):**

* Background service that manages Docker objects (images, containers, networks, volumes).
* Listens on a Unix socket or TCP socket for API requests from clients.
* Uses **containerd** for container lifecycle management.

**3. Docker Registry:**

* Stores and distributes Docker images (public: Docker Hub, or private registries).

**Architecture flow:**

```
Docker CLI → Docker Daemon → containerd → runc → Linux Kernel (cgroups, namespaces)
```

---

### **62. What is the role of containerd?**

`containerd` is a **container runtime daemon** that handles the **low-level container lifecycle** operations such as:

* Image transfer & storage (pull/push)
* Container creation, execution, and supervision
* Snapshot management

It acts as an interface between **Docker Engine** and the **runc runtime** (which actually creates containers).

**In short:**
`dockerd` (high-level management) → `containerd` (runtime orchestration) → `runc` (container creation).

---

### **63. What is OCI (Open Container Initiative)?**

OCI = **Open Container Initiative**, a Linux Foundation project that standardizes container technology.

It defines:

1. **OCI Image Specification:**
   – Format for building and storing container images.
2. **OCI Runtime Specification:**
   – Defines how to run containers (namespaces, cgroups, process isolation).

**Why it matters:**
Ensures interoperability — any OCI-compliant image can run with any OCI-compliant runtime (e.g., Docker, Podman, CRI-O).

---

### **64. What are layers in Docker images?**

Docker images are built in **layers**, each representing an instruction in the Dockerfile (`FROM`, `RUN`, `COPY`, etc.).

**Key facts:**

* Layers are **read-only** and **cached**.
* New layers are added for changes; old layers are reused (build caching).
* Reduces storage and build time.

**Example:**

```Dockerfile
FROM ubuntu:20.04       # Base layer
RUN apt-get install nginx  # Creates new layer
COPY app/ /var/www/html    # Adds another layer
```

---

### **65. How does Docker use union file systems?**

Docker uses **UnionFS (Union File System)** like **OverlayFS**, which merges multiple filesystem layers into a single unified view.

**Mechanism:**

* Each image layer is **read-only**.
* When a container runs, Docker adds a **writable layer** on top.
* Changes made inside a container are written only to this top writable layer.

**Benefits:**

* Efficient storage (shared base layers)
* Fast container creation (layer reuse)

---

### **66. What is the base image?**

A **base image** is the **starting point** for a Docker image build — the foundation on which you install software and run applications.

**Types:**

1. **Official OS base images:**
   e.g., `ubuntu:20.04`, `debian`, `alpine`
2. **Scratch (empty base image):**
   Used to create **minimal images** (for Go or C binaries)

**Example:**

```Dockerfile
FROM ubuntu:22.04
```

Or a scratch image:

```Dockerfile
FROM scratch
COPY myapp /
CMD ["/myapp"]
```

---

### **67. What are ephemeral containers?**

**Ephemeral containers** are **temporary, short-lived containers** created primarily for **debugging** running containers or troubleshooting environments without restarting them.

**Key points:**

* Don’t have persistent storage or networking.
* Introduced via `kubectl debug` in Kubernetes and `docker run --rm` in Docker.
* Automatically removed after exit.

**Example:**

```bash
docker run --rm -it ubuntu bash
```

(`--rm` removes it after exit — hence ephemeral.)

---

### **68. What’s the difference between image and snapshot?**

| Feature     | Docker Image                      | Snapshot                                                     |
| ----------- | --------------------------------- | ------------------------------------------------------------ |
| Definition  | Immutable template for containers | Point-in-time copy of a container’s writable layer           |
| Purpose     | Used to create containers         | Used to save container state                                 |
| Persistence | Permanent (reusable)              | Temporary (for rollback or backup)                           |
| Creation    | `docker build`, `docker commit`   | `docker commit <container> <newimage>` can act like snapshot |

In Docker, `docker commit` behaves like creating a snapshot of a running container → produces a new image.

---

### **69. What are official images?**

**Official images** are **curated, verified, and maintained** images published by Docker or the community on **Docker Hub**.

**Examples:** `nginx`, `redis`, `ubuntu`, `mysql`, `node`, `python`

**Characteristics:**

* Security-verified and regularly updated
* Follow Docker best practices
* No namespace prefix (e.g., `nginx:latest`, not `username/nginx`)

**Check:**

```bash
docker pull nginx
```

---

### **70. What is Alpine Linux and why is it popular in Docker?**

**Alpine Linux** is a **minimal, security-focused Linux distribution** designed for small container images.

**Why it’s popular:**

* **Extremely lightweight** (~5 MB base image)
* **Faster builds & deployments**
* **Lower attack surface**
* **Package manager (apk)** for quick installs

**Example:**

```Dockerfile
FROM alpine:latest
RUN apk add --no-cache python3 py3-pip
```

**Use case:** Ideal for microservices or cloud-native apps where minimal footprint is key.

---

Excellent — these **Q71–Q80** cover **core container runtime operations, resource limits, and lifecycle management** — practical and common in DevOps/Cloud Engineer interviews.

---

### **71. How do you pass environment variables to a container?**

You can pass environment variables using the **`-e`** or **`--env`** option in `docker run` or via **Dockerfile / Compose**.

**Example 1 — Command line:**

```bash
docker run -e DB_USER=admin -e DB_PASS=secret myapp
```

**Example 2 — from file:**

```bash
docker run --env-file .env myapp
```

**Example 3 — Dockerfile:**

```Dockerfile
ENV APP_ENV=production
```

**Example 4 — Docker Compose:**

```yaml
environment:
  - APP_ENV=production
  - DB_USER=admin
```

---

### **72. How do you map host ports to container ports?**

Use the **`-p`** or **`--publish`** flag in `docker run`:

**Syntax:**

```bash
docker run -p <host_port>:<container_port> <image>
```

**Example:**

```bash
docker run -d -p 8080:80 nginx
```
➡️ Maps **port 80 inside the container** to **8080 on the host**
You can verify with `docker ps`.

---

### **73. How to inspect container details?**

Use `docker inspect` to get **detailed JSON output** of container configuration and runtime info.

**Example:**

```bash
docker inspect <container_id_or_name>
```

**To get specific info (e.g., IP address):**

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_id>
```

**Useful for:**

* Volume mappings
* Environment variables
* Network details
* Mount points
* Logs and metadata

---

### **74. How to get IP address of a running container?**

You can get it using the `docker inspect` command:

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_name>
```

Or check all containers’ IPs:

```bash
docker ps -q | xargs docker inspect -f '{{.Name}} - {{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
```

---

### **75. How do you execute a command inside a running container?**

Use `docker exec` with `-it` for interactive mode.

**Examples:**

```bash
docker exec -it <container_name> /bin/bash
```

or if Bash is not available:

```bash
docker exec -it <container_name> sh
```

To run a specific command:

```bash
docker exec -it webapp ls /var/www/html
```

---

### **76. How to restart a container automatically if it stops?**

Use the **`--restart`** policy flag in `docker run`.

**Policies:**

* `no` – (default) never restart
* `on-failure` – restart only on non-zero exit
* `always` – always restart
* `unless-stopped` – restart unless manually stopped

**Example:**

```bash
docker run -d --restart unless-stopped nginx
```

---

### **77. How do you set memory limits for a container?**

Use the **`--memory`** flag to cap container RAM usage.

**Example:**

```bash
docker run -d --memory="512m" nginx
```

**Additional options:**

* `--memory-swap` – total memory + swap
* `--memory-reservation` – soft limit (used for scheduling)

**Example with swap:**

```bash
docker run -d --memory="512m" --memory-swap="1g" myapp
```

---

### **78. How to set CPU limits for a container?**

There are several flags for CPU control:

**Option 1: `--cpus`**

```bash
docker run -d --cpus="1.5" myapp
```

→ limits to 1.5 CPU cores.

**Option 2: `--cpu-shares`**

```bash
docker run -d --cpu-shares=512 myapp
```

→ relative weight (default 1024 = 1 full share).

**Option 3: Pin to specific cores**

```bash
docker run -d --cpuset-cpus="0,1" myapp
```

→ container can run only on CPU 0 and 1.

---

### **79. How to create a container that removes itself when stopped?**

Use the **`--rm`** flag. It automatically removes the container filesystem and metadata after exit.

**Example:**

```bash
docker run --rm -it ubuntu bash
```

**Use Case:**
Temporary debugging, short-lived jobs, CI/CD build/test containers.

---

### **80. How do you rename a Docker image?**

Docker images themselves can’t be directly “renamed,” but you can **tag** them with a new name and remove the old tag.

**Example:**

```bash
docker tag oldimage:latest newimage:latest
docker rmi oldimage:latest
```

This effectively “renames” it by re-tagging and removing the old name.

---

Perfect 👏 — these **Q81–Q90** focus on Docker’s **core architecture, container isolation, pros/cons, and technical internals** — all common in DevOps interviews for mid–senior engineers.

---

### **81. What are the main components of Docker?**

Docker consists of several core components that work together to build, run, and manage containers:

| Component                     | Description                                                                             |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| **Docker Client**             | CLI tool (`docker`) used to send commands to the Docker daemon.                         |
| **Docker Daemon (`dockerd`)** | Background process that manages Docker objects (images, containers, volumes, networks). |
| **Docker Images**             | Immutable, read-only templates used to create containers.                               |
| **Docker Containers**         | Running instances of images that encapsulate applications.                              |
| **Docker Registry**           | Repository for storing and distributing images (e.g., Docker Hub).                      |
| **Docker Compose**            | Tool to define and manage multi-container applications using YAML.                      |

**Architecture Flow:**

```
Docker CLI → Docker Daemon → containerd → runc → Linux Kernel (namespaces + cgroups)
```

---

### **82. Explain how containers achieve isolation.**

Containers achieve **process and resource isolation** using **Linux kernel features**:

1. **Namespaces** → Isolate system resources per container:

   * `pid` (process IDs)
   * `net` (network interfaces)
   * `mnt` (file systems)
   * `uts` (hostname)
   * `ipc` (inter-process communication)
   * `user` (user and group IDs)

2. **Control Groups (cgroups)** → Limit and prioritize resource usage:

   * CPU, memory, disk I/O, and network bandwidth control.

3. **Union File System (OverlayFS)** → Provides isolated and layered filesystem per container.

**Result:**
Each container behaves like an independent system but shares the host kernel.

---

### **83. What are some advantages of using Docker?**

✅ **Key Benefits:**

1. **Portability:** Run anywhere — on-prem, cloud, or across OSes.
2. **Consistency:** Same environment for development, testing, and production.
3. **Efficiency:** Lightweight and fast compared to full VMs.
4. **Isolation:** Containers run isolated from each other.
5. **Scalability:** Easily scale microservices and stateless workloads.
6. **Version Control:** Images are immutable and versioned.
7. **Faster CI/CD:** Speeds up build, test, and deploy cycles.

---

### **84. What are some disadvantages of Docker?**
⚠️ **Limitations / Challenges:**

1. **Security:** Containers share the same kernel — higher attack surface than VMs.
2. **Persistent Storage:** Data loss risk without volume management.
3. **Networking Complexity:** Multi-container communication can be tricky.
4. **Monitoring & Logging:** Requires external tools for visibility.
5. **Performance Overhead:** Slight overhead compared to native execution.
6. **Windows/Mac limitations:** Non-Linux hosts rely on virtualization (e.g., WSL2, Hyper-V).

---

### **85. What are Docker tags used for?**

Docker **tags** label different versions or variants of the same image.

**Syntax:**

```
<repository>:<tag>
```

**Examples:**

```bash
nginx:latest
nginx:1.25.2
python:3.10-slim
```

**Purpose:**

* Distinguish versions (`1.0`, `2.0`)
* Indicate environments (`dev`, `prod`)
* Manage image updates easily.

**Default tag:** `latest` (if none specified).

---

### **86. What are image layers and how do they help?**

Each Docker image is made up of **layers**, representing a filesystem change (e.g., file added, package installed).

**Example:**

```Dockerfile
FROM ubuntu
RUN apt-get update
RUN apt-get install -y nginx
COPY . /app
```

Each instruction = new layer.

**Advantages:**

* **Caching:** Reuse unchanged layers to speed up builds.
* **Storage efficiency:** Shared layers between images.
* **Version control:** Easier rollback and incremental builds.

---

### **87. Can you run multiple containers from the same image?**

✅ **Yes**, absolutely.

You can start **any number of containers** from a single image — each container is an **isolated runtime instance**.

**Example:**

```bash
docker run -d --name web1 nginx
docker run -d --name web2 nginx
```

Both run from the same `nginx` image, but have separate:

* Filesystems
* Network interfaces
* Process spaces

---

### **88. Can containers have persistent storage?**

✅ **Yes**, using **Volumes** or **Bind Mounts**.

* **Volumes** (managed by Docker):

  ```bash
  docker run -v mydata:/data myapp
  ```

  Data persists even if the container is deleted.

* **Bind Mounts** (host path mapped to container path):

  ```bash
  docker run -v /host/data:/container/data myapp
  ```

* **Tmpfs Mounts:** Temporary in-memory storage for fast ephemeral data.

**Purpose:** Retain logs, DB data, or application state beyond container lifecycle.

---

### **89. How is Docker different from Podman?**

| Feature                      | **Docker**                         | **Podman**                      |
| ---------------------------- | ---------------------------------- | ------------------------------- |
| **Daemon**                   | Requires Docker daemon (`dockerd`) | Daemonless architecture         |
| **Rootless mode**            | Optional                           | Native rootless support         |
| **CLI compatibility**        | Docker CLI                         | Docker-compatible CLI           |
| **Container runtime**        | Uses `containerd` & `runc`         | Uses `crun` or `runc`           |
| **Security**                 | Runs containers as root (default)  | Runs as non-root by default     |
| **Systemd integration**      | Manual setup                       | Native systemd support          |
| **Kubernetes compatibility** | via Docker Desktop or Mirantis     | Built-in `podman generate kube` |

**In short:**
Podman = a more **secure, daemonless alternative** to Docker with better **rootless** operation.

---

### **90. What are Docker namespaces?**

**Namespaces** are a Linux kernel feature Docker uses to **isolate resources** between containers.

Each container runs in its own set of namespaces:

| Namespace | Isolates                                                  |
| --------- | --------------------------------------------------------- |
| **PID**   | Process IDs (each container has its own process tree)     |
| **NET**   | Network interfaces, IP addresses, ports                   |
| **IPC**   | Inter-process communication (message queues, semaphores)  |
| **MNT**   | Filesystems (each container has its own root FS)          |
| **UTS**   | Hostname and domain name                                  |
| **USER**  | User and group IDs (root inside container ≠ root on host) |

This ensures that processes inside a container can’t “see” or affect others outside it.

---

Excellent 👍 — here are **Q91–Q100**, covering **Docker CLI basics, Swarm, Compose, registries, and cleanup operations** — these are common for DevOps/Cloud & CI/CD-focused interviews.

---

### **91. How do you check Docker version?**

Use the following commands:

```bash
docker version
```

Shows **client and server versions** (Docker Engine, API version, etc.)

or

```bash
docker --version
```

Simpler, shows only the version number (e.g., `Docker version 27.1.1, build 123abc`).

---

### **92. What command shows Docker info?**

Use:

```bash
docker info
```

This displays **detailed information** about the Docker installation:

* Server version and storage driver
* Number of containers and images
* Plugins (volume, network)
* Docker root directory
* Kernel version and OS
* Swarm mode status

It’s useful for debugging environment issues.

---

### **93. What is Docker Swarm?**

**Docker Swarm** is Docker’s **native container orchestration tool** that allows managing a **cluster of Docker nodes** as a single virtual system.

**Key Features:**

* Cluster management via Swarm Mode (`docker swarm init`)
* Service deployment and scaling (`docker service create`, `docker service scale`)
* Load balancing and service discovery
* Rolling updates and rollback
* Secure TLS communication between nodes

**Example workflow:**

```bash
docker swarm init
docker service create --name web -p 80:80 nginx
docker service scale web=3
```

**Note:**
Kubernetes has largely replaced Swarm in enterprise environments, but Swarm remains simpler for small clusters.

---

### **94. What is Docker Compose?**

**Docker Compose** is a tool to define and manage **multi-container applications** using a YAML file (`docker-compose.yml`).

**Benefits:**

* Manage multiple containers as one unit.
* Define networking, volumes, environment variables, and dependencies.
* Simple commands like:

  ```bash
  docker-compose up -d
  docker-compose down
  ```

**Example:**

```yaml
version: '3'
services:
  web:
    image: nginx
    ports:
      - "8080:80"
  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: example
```

---

### **95. Can a container run multiple processes?**

✅ **Yes**, but it’s not recommended by best practices.

Containers are meant to run **a single process** (microservice pattern).
However, you can run multiple processes using:

* **Process managers** (e.g., `supervisord`, `systemd`)
* **Shell scripts** that start multiple services

**Example:**

```bash
CMD service nginx start && service php-fpm start && tail -f /dev/null
```

**Better practice:** Use separate containers for each process and link them with Docker Compose or Kubernetes.

---

### **96. How do you clean up unused Docker objects?**

Docker provides multiple cleanup commands:

* Remove stopped containers:

  ```bash
  docker container prune
  ```

* Remove unused images:

  ```bash
  docker image prune -a
  ```

* Remove unused networks:

  ```bash
  docker network prune
  ```

* Remove all unused data (containers, images, volumes, build cache):

  ```bash
  docker system prune -a --volumes
  ```

**Tip:** Run periodically in CI/CD or cron to free disk space.

---

### **97. What are Docker registries?**

A **Docker registry** is a **repository for storing and distributing Docker images**.

**Types:**

* **Public:** e.g., Docker Hub, GitHub Container Registry, Azure Container Registry (ACR)
* **Private:** self-hosted registries (for internal use)

Registries store **repositories**, and each repository contains **tagged image versions**.

**Example:**

```
docker pull nginx:latest
```

This pulls from the public Docker Hub registry by default.

---

### **98. What is the difference between Docker Hub and a private registry?**

| Feature            | **Docker Hub**                     | **Private Registry**             |
| ------------------ | ---------------------------------- | -------------------------------- |
| **Hosting**        | Public cloud service by Docker     | Self-hosted or cloud-managed     |
| **Access**         | Public by default (can be private) | Fully private, controlled access |
| **Use case**       | Open-source and community sharing  | Enterprise/internal images       |
| **URL**            | `docker.io/<repo>`                 | `registry.company.com/<repo>`    |
| **Authentication** | Docker ID                          | Custom (LDAP, OAuth, etc.)       |

**Example:**

```bash
docker pull docker.io/nginx
docker pull registry.company.com/app:1.0
```

---

### **99. How do you create a local Docker registry?**

You can easily run a **local registry container** using Docker’s official image:

```bash
docker run -d -p 5000:5000 --name registry registry:2
```

Then tag and push images to it:

```bash
docker tag myapp localhost:5000/myapp
docker push localhost:5000/myapp
```

To pull:

```bash
docker pull localhost:5000/myapp
```

**Tip:** Add SSL or authentication for production use.

---

### **100. What is the `docker-compose.yml` file?**

`docker-compose.yml` is a **YAML configuration file** that defines how to run and connect multiple Docker containers.

**Sections:**

* `version:` → Compose file format version
* `services:` → Each container definition (image, ports, env, volumes)
* `volumes:` → Named volumes
* `networks:` → Custom networks

**Example:**

```yaml
version: '3'
services:
  web:
    image: nginx
    ports:
      - "8080:80"
  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: password
volumes:
  db_data:
```

**Command usage:**

```bash
docker-compose up -d
docker-compose ps
docker-compose down
```

**Purpose:** Simplifies multi-container orchestration, especially for development and testing environments.

---

Excellent 👏 — you’re now moving into **Intermediate Docker Interview Questions (Q101–Q200)**.
Let’s cover **Q101–Q120**, focusing on **Dockerfile Optimization** and **Docker Compose fundamentals** — these topics show your real-world Docker mastery in CI/CD and microservice deployments.

---

## 🧱 **Dockerfile Optimization (Q101–Q110)**

---

### **101. How can you reduce Docker image size?**

Minimizing image size improves **build speed, security, and deployment efficiency**.

**Best Practices:**

1. **Use lightweight base images**

   * e.g., `alpine`, `debian:slim`, or `scratch`
2. **Combine RUN commands**

   ```Dockerfile
   RUN apt-get update && apt-get install -y python3 && rm -rf /var/lib/apt/lists/*
   ```
3. **Use `.dockerignore`** to exclude unnecessary files (e.g., `.git`, logs).
4. **Multi-stage builds** — compile in one stage, copy final binary only.
5. **Clean temporary files** in the same layer.
6. **Use specific COPY commands** instead of copying entire context.
7. **Leverage distroless images** for minimal runtime footprint.

---

### **102. What’s the benefit of multi-stage builds?**

**Multi-stage builds** allow using multiple `FROM` statements to create **lean final images** by copying only necessary artifacts.

**Advantages:**

* Smaller final images
* Cleaner builds (no build tools in production image)
* Easier maintenance

**Example:**

```Dockerfile
# Stage 1: Build
FROM golang:1.20 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp

# Stage 2: Run
FROM alpine:latest
COPY --from=builder /app/myapp /usr/local/bin/
CMD ["myapp"]
```

✅ Only the compiled binary is included — not Go or build dependencies.

---

### **103. Explain the difference between ENTRYPOINT and CMD with examples.**

| Feature           | ENTRYPOINT                 | CMD                          |
| ----------------- | -------------------------- | ---------------------------- |
| Purpose           | Defines the executable     | Defines default arguments    |
| Override behavior | CMD arguments are appended | CMD is overridden completely |
| Example           | See below                  |                              |

**Example 1 — ENTRYPOINT with CMD:**

```Dockerfile
ENTRYPOINT ["python3"]
CMD ["app.py"]
```

→ `docker run myimage` runs `python3 app.py`
→ `docker run myimage test.py` runs `python3 test.py`

**Example 2 — CMD alone:**

```Dockerfile
CMD ["python3", "app.py"]
```

→ Can be fully replaced: `docker run myimage python3 test.py`

---

### **104. Why should you prefer COPY over ADD?**

`COPY` is **simpler and more predictable**.

| COPY                                | ADD                                    |
| ----------------------------------- | -------------------------------------- |
| Copies local files only             | Supports URLs and auto-extracts `.tar` |
| Recommended for static file copying | Can have unexpected behaviors          |

**Best Practice:**
Use `COPY` unless you need `ADD`’s special features (e.g., unpacking tarballs).

---

### **105. How to leverage build cache efficiently?**

Docker caches layers — you can reuse previous builds to speed up future builds.

**Tips:**

1. Place frequently changing instructions (like `COPY . .`) **at the end**.
2. Keep `RUN` commands deterministic (no timestamps/randomness).
3. Install dependencies before copying app code:

   ```Dockerfile
   COPY requirements.txt .
   RUN pip install -r requirements.txt
   COPY . .
   ```
4. Use `--build-arg` for environment-based caching.

---

### **106. What is `.dockerignore` used for?**

`.dockerignore` excludes files/folders from the **build context**, preventing them from being sent to the Docker daemon.

**Benefits:**

* Smaller build context → faster builds
* Keeps secrets, `.git`, and local configs out of images

**Example:**

```
.git
node_modules
*.log
.env
```

---

### **107. How to pass build-time variables to Dockerfile?**

Use the **`ARG`** instruction with `--build-arg` in `docker build`.

**Dockerfile:**

```Dockerfile
ARG VERSION=latest
RUN echo "Building version $VERSION"
```

**Build Command:**

```bash
docker build --build-arg VERSION=1.0 -t myapp:1.0 .
```

> Note: `ARG` values exist only at build-time (unlike `ENV`, which persists in containers).

---

### **108. How to override default CMD during runtime?**

You can override CMD in the `docker run` command.

**Example:**
Dockerfile:

```Dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

Override at runtime:

```bash
docker run mynginx nginx -t
```

Or override via Docker Compose:

```yaml
command: nginx -T
```

---

### **109. How can you troubleshoot a failed image build?**

✅ **Common steps:**

1. **Verbose output:**

   ```bash
   docker build --no-cache --progress=plain .
   ```
2. **Check error layer** — read logs after each `RUN`/`COPY`.
3. **Use intermediate shell debugging:**

   ```Dockerfile
   RUN echo "Step reached" && ls /app
   ```
4. **Use BuildKit logs:**

   ```bash
   DOCKER_BUILDKIT=1 docker build .
   ```
5. **Test interactively:**
   Build partial image and debug:

   ```bash
   docker run -it <partial-image> sh
   ```

---

### **110. Why use lightweight base images?**

**Lightweight images** reduce build time, attack surface, and memory footprint.

**Examples:**
`alpine`, `debian:slim`, `busybox`, or `distroless`.

**Benefits:**

* Smaller image size
* Faster deployment
* Fewer vulnerabilities
* Ideal for microservices

**Example:**

```Dockerfile
FROM python:3.12-alpine
```

→ Size: ~40 MB (vs ~1 GB full image)

---

##⚙️ **Docker Compose (Q111–Q120)**

---

### **111. What is Docker Compose used for?**

Docker Compose allows defining and managing **multi-container applications** with a single YAML configuration (`docker-compose.yml`).

**Example use cases:**

* Web app + DB + cache services
* CI/CD test environments
* Local microservice orchestration

---

### **112. How do you define multiple containers in Compose?**

By adding multiple **services** under the `services:` key.

**Example:**

```yaml
version: '3'
services:
  web:
    image: nginx
  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: password
```

---

### **113. What are Compose services?**

A **service** defines a **container configuration** (image, ports, volumes, env vars).
Each service = one container (or multiple replicas).

**Example:**

```yaml
services:
  app:
    image: myapp
    ports:
      - "5000:5000"
```

---

### **114. What are Compose networks?**

Compose automatically creates a **default bridge network** for communication between containers.
You can also define custom networks:

**Example:**

```yaml
networks:
  backend:
services:
  web:
    image: nginx
    networks:
      - backend
  db:
    image: mysql
    networks:
      - backend
```

**Benefit:** Services can talk to each other via service names (DNS-based).

---

### **115. How to start containers in Compose?**

Use:

```bash
docker-compose up -d
```

* `-d` runs in detached mode.
* Without `-d`, logs stream to terminal.

It builds images (if needed) and starts all defined services.

---

### **116. How do you stop all containers in Compose?**

```bash
docker-compose down
```

Stops and removes:

* Containers
* Networks
* Volumes (optional with `-v`)

To stop but **not remove**, use:

```bash
docker-compose stop
```

---

### **117. How do you view Compose logs?**

Use:

```bash
docker-compose logs
```

Follow logs in real-time:

```bash
docker-compose logs -f
```

View logs for a specific service:

```bash
docker-compose logs db
```

---

### **118. How do you restart Compose services?**

```bash
docker-compose restart
```

Or restart a single service:

```bash
docker-compose restart web
```

You can also use:

```bash
docker-compose up -d --force-recreate
```

---

### **119. What’s the default file name for Compose?**

Default file name:

```
docker-compose.yml
```

Docker Compose automatically detects this file in the current directory.

---

### **120. How can you specify a different Compose file name?**

Use the `-f` or `--file` flag:

**Example:**

```bash
docker-compose -f docker-compose.prod.yml up -d
```

You can even combine multiple files (for overrides):

```bash
docker-compose -f docker-compose.yml -f docker-compose.override.yml up
```

---

Excellent 👍 — you’re progressing perfectly into the **Intermediate Docker Interview Set (Q121–Q140)** covering **Environment, Variables, Volumes, Networks, and Communication** — all critical for DevOps & Cloud Engineer interviews (especially real-world Docker Compose deployments).

---

## 🌍 **Environment & Variables (Q121–Q130)**

---

### **121. How to use `.env` files in Docker Compose?**

A `.env` file allows you to define **environment variables** that Compose automatically loads.

**Example `.env`:**

```
DB_USER=admin
DB_PASS=secret
APP_ENV=production
```

**docker-compose.yml:**

```yaml
services:
  db:
    image: mysql
    environment:
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASS}
```

**Command:**

```bash
docker-compose up -d
```

✅ Compose automatically substitutes values from `.env`.

**Note:** `.env` file must be in the same directory as your `docker-compose.yml`.

---

### **122. How to pass environment variables to containers?**

You can define environment variables in several ways:

**Option 1 – Inline:**

```yaml
environment:
  - APP_ENV=prod
  - DB_USER=admin
```

**Option 2 – Key-value map:**

```yaml
environment:
  DB_USER: admin
  DB_PASS: secret
```

**Option 3 – From .env file:**

```yaml
env_file:
  - .env
```

**Option 4 – CLI override:**

```bash
docker run -e APP_ENV=dev myapp
```

---

### **123. How do you define secrets in Compose?**

Secrets store **sensitive data** (e.g., passwords, tokens) securely.

**Example:**

```yaml
version: '3.7'
services:
  db:
    image: mysql
    secrets:
      - db_password
secrets:
  db_password:
    file: ./db_password.txt
```

**Usage inside container:**
Secrets are mounted under `/run/secrets/<secret_name>`.

**Note:** Docker Swarm or Compose v3.7+ supports secrets natively.

---

### **124. How do you link containers in Compose?**

Older Compose versions used `links` to connect containers.
Now, linking is **deprecated** — replaced by **networks**.

**Legacy Example:**

```yaml
web:
  image: nginx
  links:
    - db
db:
  image: mysql
```

**Modern Equivalent:**

```yaml
services:
  web:
    image: nginx
    networks: [backend]
  db:
    image: mysql
    networks: [backend]
networks:
  backend:
```

✅ Containers communicate by service name (DNS-based).

---

### **125. How do restart policies work in Docker?**

Restart policies control **how Docker handles container restarts** when they exit or fail.

**Supported policies:**

* `no` → (default) never restart
* `always` → always restart when stopped
* `on-failure` → restart only on non-zero exit code
* `unless-stopped` → restart unless manually stopped

**Example:**

```yaml
restart: on-failure
```

---

### **126. Explain `restart: always` vs `restart: unless-stopped`.**

| Policy             | Behavior                                                                                                          |
| ------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **always**         | Always restarts container, even after Docker daemon restarts.                                                     |
| **unless-stopped** | Restarts unless manually stopped (`docker stop`). If Docker restarts, it will **not** restart stopped containers. |

✅ **Best Practice:** Use `unless-stopped` in production for controlled restarts.

---

### **127. What is the difference between `depends_on` and `links`?**

| Feature         | `depends_on`                | `links`                                                |
| --------------- | --------------------------- | ------------------------------------------------------ |
| Purpose         | Controls **startup order**  | Provides **legacy networking and environment aliases** |
| Networking      | No networking configuration | Creates network alias (deprecated)                     |
| Compose Version | Supported in v3+            | Deprecated after v3                                    |
| Example         | `depends_on: [db]`          | `links: [db]`                                          |

**Example:**

```yaml
web:
  depends_on:
    - db
```

→ Ensures `db` starts before `web`.

---

### **128. How to define volumes in Compose?**

You can define **named** or **anonymous** volumes.

**Example (Named Volume):**

```yaml
version: '3'
services:
  db:
    image: mysql
    volumes:
      - db_data:/var/lib/mysql
volumes:
  db_data:
```

**Example (Bind Mount):**

```yaml
services:
  app:
    volumes:
      - ./code:/usr/src/app
```

✅ Volumes persist data even after containers stop.

---

### **129. How to define custom networks in Compose?**

You can define and attach containers to **user-defined networks**.

**Example:**

```yaml
version: '3'
services:
  web:
    image: nginx
    networks:
      - frontend
  db:
    image: mysql
    networks:
      - backend
networks:
  frontend:
  backend:
```

**Benefits:**

* Containers can communicate by name within the same network.
* Isolates traffic between frontend/backend networks.

---

### **130. How can you override environment variables?**

You can override environment variables in multiple ways (priority order):

1. **CLI:**

   ```bash
   APP_ENV=staging docker-compose up
   ```

2. **Compose override file:**

   ```bash
   docker-compose -f docker-compose.yml -f docker-compose.override.yml up
   ```

3. **Environment variables in shell:**
   Variables from shell take precedence over `.env`.

4. **Service-level overrides** in `docker-compose.yml`.

---

## 🌐 **Networking & Communication (Q131–Q140)**

---

### **131. How do containers in different networks communicate?**

By default, **containers on different user-defined networks cannot communicate**.
To connect them:

1. Attach container to multiple networks:

   ```bash
   docker network connect <network> <container>
   ```
2. Or define multiple networks in Compose:

   ```yaml
   services:
     web:
       networks: [frontend, backend]
   ```

---

### **132. What is DNS resolution in Docker networks?**

Docker includes a **built-in DNS server** that automatically maps **container names → IP addresses**.

**Example:**
If service `db` runs in the same network as `web`,
the `web` container can connect using:

```
mysql -h db -u root -p
```

DNS is provided by Docker’s **embedded DNS resolver**, linked to the `docker0` bridge or user-defined network.

---

### **133. How can you connect an external container to an existing network?**

Use:

```bash
docker network connect <network_name> <container_name>
```

**Example:**

```bash
docker network connect backend existing-container
```

You can verify:

```bash
docker inspect <container_name> | grep Network
```

---

### **134. What are user-defined bridge networks?**

User-defined bridge networks are **custom, isolated networks** where containers can communicate securely via DNS names.

**Advantages:**

* Container name-based DNS
* Network-level isolation
* Configurable subnets and IP ranges

**Example:**

```bash
docker network create my_bridge
```

Attach containers:

```bash
docker run -d --network my_bridge nginx
```

---

### **135. Explain the role of the embedded DNS server.**

Docker’s **embedded DNS server**:

* Provides automatic name resolution for containers in user-defined networks.
* Each container can resolve other containers by **service name**.
* Works on port `127.0.0.11`.

**Example:**
`ping db` inside the `web` container resolves automatically to the `db` container IP.

---

### **136. What happens if two containers expose the same port?**

If containers are in the **same host**:

* Internally (on Docker network): ✅ Works fine (each container has isolated networking).
* Externally (published with `-p`): ❌ Conflict error if you try to map the same host port twice.

**Example:**

```bash
docker run -p 8080:80 nginx
docker run -p 8080:80 httpd  # Error: port already in use
```

---

### **137. What’s the difference between `EXPOSE` and `-p` flag?**

| Command  | Purpose                                                                                       |
| -------- | --------------------------------------------------------------------------------------------- |
| `EXPOSE` | Documentation — tells which ports container listens on. Does **not** publish port externally. |
| `-p`     | Actively publishes and maps container port → host port.                                       |

**Example:**

```Dockerfile
EXPOSE 80
```

vs

```bash
docker run -p 8080:80 nginx
```

---

### **138. How to troubleshoot container connectivity?**

**Steps:**

1. **Check network list:**

   ```bash
   docker network ls
   ```
2. **Inspect network details:**

   ```bash
   docker network inspect <network>
   ```
3. **Ping or curl inside container:**

   ```bash
   docker exec -it <container> ping <other_container>
   ```
4. **Verify IP tables (Linux):**

   ```bash
   iptables -L -n
   ```
5. **Check DNS resolution:**

   ```bash
   cat /etc/resolv.conf
   ```

---

### **139. What’s port forwarding?**

Port forwarding maps a **host port to a container port**, allowing external access to a containerized service.

**Syntax:**

```bash
docker run -p <host_port>:<container_port> <image>
```

**Example:**

```bash
docker run -p 8080:80 nginx
```

→ Requests to `localhost:8080` are forwarded to port `80` inside the container.

---

### **140. How to expose multiple ports?**

Use multiple `-p` flags or `EXPOSE` instructions.

**Example (CLI):**

```bash
docker run -p 80:80 -p 443:443 nginx
```

**Example (Dockerfile):**

```Dockerfile
EXPOSE 80 443
```

**Example (Compose):**

```yaml
ports:
  - "80:80"
  - "443:443"
```

---
