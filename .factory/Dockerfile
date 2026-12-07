# Development environment the Software Factory builds for the Works of this repository (not a production image). It meets the
# Environment contract and carries the Go toolchain go.mod asks for, so the Builder only runs go mod download.
# The official Go image is multi-arch (amd64 and arm64) and ships exactly go 1.26.1 (go.mod, mise.toml): no GOTOOLCHAIN download.
FROM golang:1.26.1-trixie

# The Environment contract: git, gh, docker CLI and daemon, sshd, python3, bash and the CA bundle.
RUN apt-get update \
 && apt-get install -y --no-install-recommends bash ca-certificates docker-cli docker.io gh git openssh-server python3 \
 && rm -rf /var/lib/apt/lists/*

# The Factory gives every command a fixed PATH, without /usr/local/go/bin.
RUN ln -s /usr/local/go/bin/* /usr/local/bin/
