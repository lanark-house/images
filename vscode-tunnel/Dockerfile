# Use Ubuntu as the base image
FROM ubuntu:latest

# Set environment variables
ENV DEBIAN_FRONTEND=noninteractive

# Install necessary packages
RUN apt-get update && \
    apt-get install -y wget sudo git curl tar && \
    wget -Lk 'https://code.visualstudio.com/sha/download?build=stable&os=cli-alpine-x64' --output-document=vscode_cli.tar.gz && \
    tar -xf vscode_cli.tar.gz && \
    mv code /usr/local/bin/

# Expose the port that code-server will use
EXPOSE 8080

# Create a user and switch to it
RUN useradd -m coder && echo "coder:password" | chpasswd && adduser coder sudo
USER coder
WORKDIR /home/coder

# Start VS Code tunnel
CMD ["/usr/local/bin/code", "tunnel", "--accept-server-license-terms"]
