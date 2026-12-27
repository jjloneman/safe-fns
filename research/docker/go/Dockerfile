# The Go adapter's image: the pinned official Go image with the adapter
# compiled in, so a run needs no network.
#
# - One stage, not a build stage plus a scratch image: the runner reports this
#   `FROM` as the image a column ran on, so it must be the one that runs.
FROM golang:1.27.5-bookworm@sha256:d545147393d9f53226bb60624f0f53a6173493c9d3eb456ec800e15b9152036e

# `GOTOOLCHAIN=local` stops `go` fetching the toolchain `go.mod` names, and
# `-buildvcs=false` skips stamping a version from `.git`, which isn't copied.
ENV GOFLAGS=-buildvcs=false \
  GOTOOLCHAIN=local

# The repo's path, so the `gofmt` and `go-vet` services, which mount the source
# over this copy, reuse this build's cache.
WORKDIR /work/research/adapters/go

# The adapter uses only the standard library, so there's nothing to download
# before the sources.
COPY go.mod *.go ./
RUN go build -o /opt/go-adapter .

ENTRYPOINT ["/opt/go-adapter"]
