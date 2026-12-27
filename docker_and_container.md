# Docker & Containerization

## 1. Containerization

Containerization is a software deployment approach that packages an
application together with its dependencies, libraries, runtime, and
necessary configuration into an isolated environment.

It helps applications run consistently across different environments,
including development, testing, and production.

### What Is a Container?

A container is an isolated instance of an application created from
a container image.

Containers share the operating system kernel but maintain isolated
processes, filesystems, and network environments.

### Main Characteristics

- Lightweight
- Portable
- Isolated
- Fast startup
- Resource-efficient
- Reproducible
- Easy to deploy and scale

---

## 2. Docker

Docker is a platform used to build, distribute, and run applications
inside containers.

It simplifies application deployment by providing consistent
execution environments.

### Main Docker Components

| Component | Description |
|---|---|
| Docker Engine | Builds and runs containers |
| Docker Image | Read-only template used to create containers |
| Docker Container | An instance of an image |
| Dockerfile | Instructions for building an image |
| Docker Hub | Registry for storing and distributing images |
| Docker Compose | Tool for managing multi-container applications |
| Docker Volume | Mechanism for persistent data storage |
| Docker Network | Enables communication between containers |

---

## 3. Docker Image vs Docker Container

### Docker Image

A Docker image is a read-only template containing everything
necessary to run an application.

It typically includes:

- Application source code or executable files
- Runtime environment
- Libraries
- Dependencies
- Configuration defaults
- Operating system user-space files

### Docker Container

A Docker container is an instance created from a Docker image.

Multiple independent containers can be created from the same image.

Each container has its own writable layer and can be started,
stopped, restarted, or removed.

### Comparison

| Feature | Image | Container |
|---|---|---|
| Definition | Read-only template | Instance of an image |
| State | Static | Running or stopped |
| Modifiable | Immutable | Has a writable layer |
| Execution | Does not execute directly | Can execute applications |
| Reusability | Creates multiple containers | Individual instance |
| Storage | Image layers | Image layers and writable layer |

### Relationship

    Docker Image
         |
         +--- Container 1
         |
         +--- Container 2
         |
         +--- Container 3

An image can be compared to a class in object-oriented programming,
while a container can be compared to an instance of that class.

---

## 4. Docker vs Virtual Machines

Virtual machines and containers both provide isolated execution
environments, but they use different virtualization approaches.

### Virtual Machine (VM)

A virtual machine virtualizes hardware and runs a complete guest
operating system with its own kernel.

Each virtual machine typically contains:

- Guest operating system
- Operating system kernel
- Libraries
- Dependencies
- Application

### Container

A container provides operating-system-level isolation and shares
the underlying operating system kernel with other containers.

It does not require a separate guest operating system for each
application.

### Virtual Machine Architecture

    +----------------+  +----------------+
    | Application A  |  | Application B  |
    | Dependencies   |  | Dependencies   |
    | Guest OS       |  | Guest OS       |
    +----------------+  +----------------+
    |             Hypervisor             |
    +------------------------------------+
    |          Host Infrastructure       |
    +------------------------------------+

### Container Architecture

    +----------------+  +----------------+
    | Application A  |  | Application B  |
    | Dependencies   |  | Dependencies   |
    +----------------+  +----------------+
    |         Container Runtime          |
    +------------------------------------+
    |         Operating System Kernel    |
    +------------------------------------+
    |          Host Infrastructure       |
    +------------------------------------+

### Comparison

| Feature | Virtual Machine | Container |
|---|---|---|
| Virtualization | Hardware-level | OS-level |
| Operating System | Separate guest OS | Shared kernel |
| Size | Typically larger | Typically smaller |
| Startup Time | Usually slower | Usually faster |
| Resource Usage | Higher | Lower |
| Isolation | Generally stronger | Process-level isolation |
| Portability | More limited | High on compatible platforms |
| Deployment | More heavyweight | Lightweight |
| Scalability | Generally slower | Generally faster |

### Why Is Docker Different from a VM?

Docker containers share an operating system kernel instead of
running a separate operating system for every application.

This reduces resource consumption and allows multiple applications
to run efficiently on the same infrastructure.

On macOS and Windows, Docker Desktop typically uses a lightweight
Linux virtual machine to run Linux containers.

---

## 5. Dockerfile

A Dockerfile is a text file containing instructions for building
a Docker image.

It defines the application environment, dependencies, configuration,
and startup command.

### Example Dockerfile for a Java Application

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY app.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

This example assumes that app.jar has already been built.

### Common Dockerfile Instructions

| Instruction | Description |
|---|---|
| FROM | Specifies the base image |
| WORKDIR | Sets the working directory |
| COPY | Copies files into the image |
| RUN | Executes commands during image building |
| ENV | Defines environment variables |
| EXPOSE | Documents the intended container port |
| CMD | Defines the default startup command |
| ENTRYPOINT | Defines the main executable |

---

## 6. Common Docker Commands

| Command | Description |
|---|---|
| docker pull | Downloads an image |
| docker build | Builds an image |
| docker images | Lists local images |
| docker run | Creates and starts a container |
| docker ps | Lists running containers |
| docker ps -a | Lists all containers |
| docker start | Starts a stopped container |
| docker stop | Stops a running container |
| docker restart | Restarts a container |
| docker rm | Removes a container |
| docker rmi | Removes an image |
| docker logs | Displays container logs |
| docker exec | Executes a command inside a running container |
| docker inspect | Displays detailed object information |
| docker stats | Displays container resource usage |

### Example

Build an image:

```bash
docker build -t my-app .
```

Run a container:

```bash
docker run -d -p 8080:8080 --name my-container my-app
```

List running containers:

```bash
docker ps
```

View container logs:

```bash
docker logs my-container
```

Stop the container:

```bash
docker stop my-container
```

Remove the container:

```bash
docker rm my-container
```

---

## 7. Docker Volumes

Docker volumes provide persistent storage for containers.

Data stored only in a container's writable layer is lost when
the container is removed.

Volumes allow data to exist independently of the container lifecycle.

### Common Use Cases

- Database storage
- Uploaded files
- Persistent application data
- Shared data between containers

### Example

```bash
docker volume create db-data
```

```bash
docker run -d \
  --name database \
  -e POSTGRES_PASSWORD=dev-password \
  -v db-data:/var/lib/postgresql/data \
  postgres:16
```

The password in this example is for local development only.
Production credentials should be managed securely.

---

## 8. Docker Networking

Docker networking enables containers to communicate with each
other and external systems.

### Common Network Types

| Network | Description |
|---|---|
| Bridge | Communication between containers on the same Docker host |
| Host | Uses the host network directly on supported platforms |
| None | Disables external container networking |
| Overlay | Communication across multiple Docker hosts |

### Port Mapping

Port mapping makes a container's network service accessible
through a host port.

```bash
docker run -p 8080:80 nginx
```

    Host Port:      8080
    Container Port: 80

Requests sent to localhost:8080 are forwarded to port 80
inside the container.

---

## 9. Docker Compose

Docker Compose is a tool used to define and manage applications
consisting of multiple containers.

Services, networks, volumes, and configurations are defined
in a YAML file.

### Example compose.yaml

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      DB_HOST: database
      DB_PORT: 5432
      DB_NAME: mydb
      DB_USER: postgres
      DB_PASSWORD: dev-password
    depends_on:
      - database

  database:
    image: postgres:16
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: dev-password
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

The application must be configured to read these environment
variables and handle database connection retries.

The depends_on instruction controls startup order but does not
guarantee that the database is ready to accept connections.

### Common Docker Compose Commands

| Command | Description |
|---|---|
| docker compose up | Creates and starts services |
| docker compose up -d | Starts services in the background |
| docker compose down | Stops and removes service containers and networks |
| docker compose ps | Lists services |
| docker compose logs | Displays service logs |
| docker compose build | Builds service images |

### Common Use Cases

- Frontend and backend applications
- Backend and database services
- Microservices
- Local development environments
- Integration testing

---

## 10. Docker in CI/CD

Docker is widely used in Continuous Integration and Continuous
Deployment pipelines.

It provides consistent environments for building, testing,
and deploying applications.

### Typical CI/CD Workflow

    Source Code
         |
         v
    Build Docker Image
         |
         v
    Run Automated Tests
         |
         v
    Push Image to Container Registry
         |
         v
    Deploy Container
         |
         v
    Monitor Application

### Benefits in CI/CD

- Consistent build environments
- Reproducible deployments
- Simplified dependency management
- Automated testing
- Faster deployment
- Easier rollback to previous image versions
- Reduced environment-related errors

---

## 11. Real-World Scenario

Consider a Java application developed on a developer's computer.

The application requires:

- Java 21
- PostgreSQL
- Specific library versions
- Environment variables
- Network configuration

Without Docker, every developer and production server must
configure these dependencies manually.

Different configurations may cause the application to fail
in different environments.

With Docker:

1. The application environment is defined in a Dockerfile.
2. A Docker image is built.
3. The image is distributed to other environments.
4. Containers are created from the same image.
5. Docker Compose manages the application and database services.
6. The application runs in a consistent environment.

This reduces the common problem:

"It works on my machine."

However, differences in hardware architecture, external services,
runtime configuration, and available resources can still cause
environment-specific problems.

---

## 12. Docker Best Practices

- Use small and trusted base images.
- Pin dependency and image versions.
- Avoid using the latest tag in production.
- Never store passwords or API keys inside images.
- Use environment variables for non-sensitive configuration.
- Use secret management for sensitive credentials.
- Run containers as non-root users whenever possible.
- Use volumes for persistent data.
- Use .dockerignore to exclude unnecessary files.
- Use multi-stage builds to reduce image size.
- Regularly update and scan images for vulnerabilities.
- Configure health checks.
- Monitor container resource usage and logs.

---

## 13. Benefits

- Consistent development and production environments.
- Simplified application deployment.
- Improved portability and reproducibility.
- Efficient resource utilization.
- Faster application startup.
- Simplified dependency management.
- Easier collaboration between developers.
- Improved CI/CD workflows.
- Easier application scaling.
- Reduced environment-related errors.