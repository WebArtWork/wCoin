# The chain binary in a small image.
#   docker build -f deploy/docker/Dockerfile -t wcoind .
FROM golang:1.27-trixie AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN make build

FROM debian:trixie-slim
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl jq && rm -rf /var/lib/apt/lists/*
COPY --from=build /src/build/wcoind /usr/local/bin/wcoind
RUN useradd -m -u 1000 demo
USER demo
WORKDIR /home/demo
# p2p, rpc, grpc, rest, prometheus
EXPOSE 26656 26657 9090 1317 26660
ENTRYPOINT ["wcoind"]
CMD ["start", "--home", "/home/demo/.wcoin"]
