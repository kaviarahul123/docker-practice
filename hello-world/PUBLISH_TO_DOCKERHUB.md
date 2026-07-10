# Publishing Your Docker Image to Docker Hub

Docker Hub is the official public registry for Docker images. This guide will walk you through publishing your hello-world image.

## Prerequisites

1. **Docker installed** on your machine
2. **Docker Hub account** - Sign up at https://hub.docker.com (it's free!)
3. **Your hello-world image built locally**

## Step-by-Step Guide

### Step 1: Create a Docker Hub Account
1. Go to https://hub.docker.com
2. Click "Sign Up"
3. Fill in your details and create an account
4. Verify your email
5. Remember your **username** - you'll need it!

### Step 2: Login to Docker Hub from Command Line

Open your terminal and run:
```bash
docker login
```

You'll be prompted for:
- **Username**: Your Docker Hub username
- **Password**: Your Docker Hub password

**Output should show:**
```
Login Succeeded
```

### Step 3: Tag Your Image Correctly

Docker Hub requires images to be tagged in this format:
```
<docker-hub-username>/<repository-name>:<tag>
```

**Example:** If your username is `johndoe`:
```bash
docker tag hello-world:1.0 johndoe/hello-world:1.0
```

You can also tag it as `latest`:
```bash
docker tag hello-world:1.0 johndoe/hello-world:latest
```

**Verify the tags:**
```bash
docker images
```

You should see both:
- `hello-world:1.0`
- `johndoe/hello-world:1.0`
- `johndoe/hello-world:latest`

### Step 4: Push to Docker Hub

Push your tagged image:
```bash
docker push johndoe/hello-world:1.0
```

Also push the latest tag:
```bash
docker push johndoe/hello-world:latest
```

**Expected output:**
```
The push refers to repository [docker.io/johndoe/hello-world]
...
1.0: digest: sha256:abc123... size: 1234
```

### Step 5: Verify on Docker Hub

1. Go to https://hub.docker.com
2. Log in with your credentials
3. Click on "Repositories" in the left sidebar
4. You should see `hello-world` in your list!
5. Click on it to view details, tags, and a pull command

## Complete Example Commands

```bash
# 1. Build the image locally
cd hello-world
docker build -t hello-world:1.0 .

# 2. Login to Docker Hub
docker login

# 3. Tag the image (replace 'johndoe' with your username)
docker tag hello-world:1.0 johndoe/hello-world:1.0
docker tag hello-world:1.0 johndoe/hello-world:latest

# 4. Push to Docker Hub
docker push johndoe/hello-world:1.0
docker push johndoe/hello-world:latest

# 5. Test by pulling from Docker Hub (in a new terminal or after removing local image)
docker pull johndoe/hello-world:1.0
docker run johndoe/hello-world:1.0
```

## How Others Can Use Your Image

Once published, anyone can pull and run your image:

```bash
docker pull johndoe/hello-world:1.0
docker run johndoe/hello-world:1.0
```

Output:
```
Hello World from Docker!
```

## Useful Docker Hub Commands

```bash
# Logout from Docker Hub
docker logout

# View login info
cat ~/.docker/config.json

# Check image details on Hub
docker inspect johndoe/hello-world:1.0

# View push history
docker history johndoe/hello-world:1.0
```

## Creating a README for Your Docker Hub Repository

1. In your GitHub repository, create a file at the root: `hello-world-README.md`
2. Go to your Docker Hub repository page
3. Click "Edit" → "Full Description"
4. Copy and paste your README content
5. Click "Save"

**Example Docker Hub README:**
```markdown
# Hello World Docker Image

A simple Docker image to learn how Docker works.

## Quick Start

```bash
docker pull <username>/hello-world:latest
docker run <username>/hello-world:latest
```

## Output
```
Hello World from Docker!
```

## Source Code
https://github.com/kaviarahul123/docker-practice/tree/main/hello-world
```

## Troubleshooting

### "Error response from daemon: pull access denied"
- Make sure you tagged the image with your Docker Hub username
- Verify your image is public (not private)

### "denied: requested access to the resource is denied"
- Run `docker login` again
- Check your credentials are correct
- Ensure you're logged in before pushing

### "Repository name must be lowercase"
- Docker Hub usernames/repos must be lowercase
- Use: `docker tag hello-world:1.0 johndoe/hello-world:1.0` (not `JohnDoe`)

## Next Steps

1. **Add a description** to your Docker Hub repository
2. **Add badges** to your GitHub README linking to Docker Hub
3. **Automate builds** - Connect your GitHub repo to Docker Hub for automatic builds
4. **Create more images** - Try with Python, Node.js, or other languages

## Useful Links

- Docker Hub: https://hub.docker.com
- Docker Documentation: https://docs.docker.com
- Best Practices: https://docs.docker.com/develop/dev-best-practices/
- Official Images: https://hub.docker.com/search?q=&type=image&image_filter=official
