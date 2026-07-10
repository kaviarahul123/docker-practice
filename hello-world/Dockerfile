# Use a base image
FROM ubuntu:22.04

# Set working directory
WORKDIR /app

# Create a simple hello world script
RUN echo '#!/bin/bash' > hello.sh && \
    echo 'echo "Hello World from Docker!"' >> hello.sh && \
    chmod +x hello.sh

# Command to run when container starts
CMD ["./hello.sh"]
