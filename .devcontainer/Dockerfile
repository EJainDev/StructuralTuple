ARG BASE=gcc:16.2.0-trixie
FROM ${BASE}

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates wget ninja-build libgtest-dev git && \
    rm -rf /var/lib/apt/lists/*

RUN wget -q https://github.com/Kitware/CMake/releases/download/v4.4.3/cmake-4.4.3-linux-x86_64.sh -O /tmp/cmake.sh && \
    bash /tmp/cmake.sh --skip-license --prefix=/usr/local && rm /tmp/cmake.sh

WORKDIR /workspaces
