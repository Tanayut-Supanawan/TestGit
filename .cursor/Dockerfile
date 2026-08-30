FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# System toolchain for this classic ASP.NET Web Forms project.
#
# Mono runs the .NET Framework Web Forms runtime (.aspx pages). Modern `dotnet`
# does NOT support Web Forms, so Mono is the correct choice here.
#
# The distro-packaged `mono-xsp4` (4.2) crashes on Mono 6.8 because Mono removed
# the legacy TLS provider it references (Mono.Security.Protocol.Tls). XSP 4.7.1
# fixes that, so we build it from source instead of using the apt package.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
        mono-complete \
        build-essential \
        libtool \
        libtool-bin \
        autoconf \
        automake \
        pkg-config \
    && rm -rf /var/lib/apt/lists/*

# Build and install XSP 4.7.1 (the Mono ASP.NET development web server).
ARG XSP_VERSION=4.7.1
RUN curl -fsSL -o /tmp/xsp.tar.gz \
        "https://github.com/mono/xsp/archive/refs/tags/${XSP_VERSION}.tar.gz" \
    && mkdir -p /tmp/xsp-src \
    && tar xzf /tmp/xsp.tar.gz -C /tmp/xsp-src --strip-components=1 \
    && cd /tmp/xsp-src \
    && ./autogen.sh --prefix=/usr \
    && make \
    && make install \
    && cd / \
    && rm -rf /tmp/xsp-src /tmp/xsp.tar.gz

# The `ubuntu` user (uid 1000) ships with the ubuntu:24.04 base image.
USER ubuntu
