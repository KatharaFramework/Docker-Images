FROM --platform=$BUILDPLATFORM debian:12 AS builder

ARG BUILDARCH
ARG ONOS_REPO=https://github.com/ONOS-resurrection-project/onos-classic.git
ARG ONOS_BRANCH=master
ARG ONOS_PROFILE=default
ARG BAZEL_VERSION=6.0.0-pre.20220421.3

ENV DEBIAN_FRONTEND="noninteractive"

# dependencies:
RUN echo "deb http://deb.debian.org/debian bullseye main" > /etc/apt/sources.list.d/bullseye.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        apt-transport-https \
        build-essential \
        bzip2 \
        ca-certificates \
        curl \
        git \
        gnupg \
        perl \
        python2 \
        python3 \
        unzip \
        wget \
        zip && \
    rm -f /etc/apt/sources.list.d/bullseye.list && \
    wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public \
        | gpg --dearmor -o /usr/share/keyrings/adoptium.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/adoptium.gpg] https://packages.adoptium.net/artifactory/deb bookworm main" \
        > /etc/apt/sources.list.d/adoptium.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends temurin-11-jdk && \
    rm -rf /var/lib/apt/lists/*

# Install Bazel
RUN ARCH="${BUILDARCH:-$(dpkg --print-architecture)}" && \
    case "${ARCH}" in \
        amd64) BAZEL_ARCH="x86_64" ;; \
        arm64) BAZEL_ARCH="arm64" ;; \
        *) echo "Unsupported BUILDARCH: ${ARCH}" >&2; exit 1 ;; \
    esac && \
    wget -q "https://releases.bazel.build/6.0.0/rolling/${BAZEL_VERSION}/bazel-${BAZEL_VERSION}-linux-${BAZEL_ARCH}" \
        -O /usr/local/bin/bazel && \
    chmod +x /usr/local/bin/bazel

# clone ONOS and compile the source 
WORKDIR /src/onos
RUN git clone --depth 1 --branch "${ONOS_BRANCH}" "${ONOS_REPO}" .
RUN bazel build //:onos-package --define profile="${ONOS_PROFILE}"

# Extract the compiled ONOS tarball
RUN mkdir -p /output && \
    tar -xzf /src/onos/bazel-bin/onos.tar.gz -C /output --strip-components=1 && \
    rm -rf /output/apache-karaf-*/bin/*.bat /output/apache-karaf-*/bin/contrib/karaf-service-win.exe

# combining onos with kathara
FROM kathara/core:latest
LABEL org.opencontainers.image.authors="Kathara Team <contact@kathara.org>"

ENV DEBIAN_FRONTEND="noninteractive"

# jre-11
RUN wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public \
        | gpg --dearmor -o /usr/share/keyrings/adoptium.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/adoptium.gpg] https://packages.adoptium.net/artifactory/deb bookworm main" \
        > /etc/apt/sources.list.d/adoptium.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends temurin-11-jre && \
    ln -s "/usr/lib/jvm/temurin-11-jre-$(dpkg --print-architecture)" /usr/lib/jvm/java-11-temurin && \
    apt-get clean && \
    rm -rf /tmp/* /var/lib/apt/lists/* /var/tmp/*

ENV JAVA_HOME="/usr/lib/jvm/java-11-temurin"
ENV EXTRA_JAVA_OPTS="-Djdk.util.zip.disableZip64ExtraFieldValidation=true"
ENV ONOS_HOME="/opt/onos"
ENV ONOS_USER="onos"
ENV PATH="${PATH}:${ONOS_HOME}/bin"

# Copy ONOS runtime package
COPY --from=builder /output /opt/onos

# script to start onos automatically when the container runs
RUN printf '%s\n' \
    '#!/bin/bash' \
    'set -euo pipefail' \
    'export ONOS_HOME="${ONOS_HOME:-/opt/onos}"' \
    'export ONOS_APPS="${ONOS_APPS:-drivers,openflow,gui2}"' \
    'exec "${ONOS_HOME}/bin/onos-service" "$@"' \
    > /usr/local/bin/start-onos && \
    chmod +x /usr/local/bin/start-onos

# ONOS CLI wrapper
RUN printf '%s\n' \
    '#!/bin/bash' \
    'TARGET="onos@localhost"' \
    'if [ $# -gt 0 ]; then' \
    '    case "$1" in' \
    '        *@*) TARGET="$1"; shift ;;' \
    '        localhost|[0-9]*.[0-9]*.[0-9]*.[0-9]*) TARGET="onos@$1"; shift ;;' \
    '    esac' \
    'fi' \
    'exec ssh -q -p 8101 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null "$TARGET" "$@"' \
    > /usr/local/bin/onos && \
    chmod +x /usr/local/bin/onos

EXPOSE 6653 6640 8181 8101 9876

WORKDIR /
