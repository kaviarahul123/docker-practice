# Hello World Docker Image

This is a simple Docker example to understand how to create a Docker image.

## What is a Docker Image?
A Docker image is a lightweight, standalone, executable package that contains everything needed to run an application (code, runtime, libraries, dependencies, and environment variables).

## Project Structure
```
hello-world/
├── Dockerfile      # Instructions to build the image
├── hello.sh        # (Created during build) Simple shell script
└── README.md       # This file
```

## How to Build the Docker Image

1. **Navigate to the directory:**
   ```bash
   cd hello-world
   ```

2. **Build the image:**
   ```bash
   docker build -t hello-world:1.0 .
   ```
   - `-t hello-world:1.0` - Tags the image with name `hello-world` and version `1.0`
   - `.` - Uses the Dockerfile in the current directory

3. **Verify the image was created:**
   ```bash
   docker images
   ```
   You should see `hello-world` in the list.

## How to Run the Docker Container

1. **Run the container:**
   ```bash
   docker run hello-world:1.0
   ```

2. **Expected output:**
   ```
   Hello World from Docker!
   ```

## Understanding the Dockerfile

Let's break down each line:

```dockerfile
FROM ubuntu:22.04
```
- Specifies the base image (starting point). Here we're using Ubuntu 22.04.
- Every Dockerfile must start with a `FROM` instruction.

```dockerfile
WORKDIR /app
```
- Sets the working directory inside the container to `/app`.
- Any subsequent commands run from this directory.

```dockerfile
RUN echo '#!/bin/bash' > hello.sh && \
    echo 'echo "Hello World from Docker!"' >> hello.sh && \
    chmod +x hello.sh
```
- `RUN` executes commands during the image build process.
- Creates a simple shell script called `hello.sh`
- Makes it executable with `chmod +x`
- The `\` allows continuing the command on the next line.

```dockerfile
CMD ["./hello.sh"]
```
- Specifies the default command to run when a container starts.
- When you run the container, it will execute `./hello.sh`

## Key Docker Concepts

### Image vs Container
- **Image**: A blueprint (like a class in programming)
- **Container**: A running instance of an image (like an object)

### Useful Docker Commands

```bash
# List all images
docker images

# List running containers
docker ps

# List all containers (running and stopped)
docker ps -a

# Remove an image
docker rmi hello-world:1.0

# Remove a container
docker rm <container-id>

# View image history
docker history hello-world:1.0

# Inspect an image
docker inspect hello-world:1.0
```

## Next Steps

1. Try modifying the `echo` commands in the Dockerfile to print different messages
2. Create a Python/Node.js version of this hello world example
3. Learn about:
   - `COPY` and `ADD` instructions to add files to the image
   - `ENV` for environment variables
   - `EXPOSE` for port mapping
   - `VOLUME` for persistent storage
   - Multi-stage builds for optimization

## Tips

- Always give your images meaningful tags
- Keep images small and focused on one purpose
- Use `.dockerignore` to exclude unnecessary files
- Order Dockerfile instructions from least to most frequently changed (for layer caching)
