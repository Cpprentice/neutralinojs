
FROM mcr.microsoft.com/devcontainers/base:ubuntu-20.04

ENV DEBIAN_FRONTEND=noninteractive

# Basic development tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    git \
    curl \
    wget \
    ca-certificates \
    pkg-config \
    python3 \
    python3-pip \
    \
    # C++ build system
    cmake \
    ninja-build \
    \
    # Linux GUI dependencies
    libgtk-3-dev \
    libglib2.0-dev \
    libxrandr-dev \
    \
    # Ubuntu 22.04 and later
    # libwebkit2gtk-4.1-dev \
    # Ubuntu 20.04 and later
    libwebkit2gtk-4.0-dev \
    # Useful debugging tools
    gdb \
    \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspaces
