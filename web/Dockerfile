# syntax=docker/dockerfile:1
# Adapter for orkestr build context "web": clones the full repo and
# builds the full-stack Memos image (see /Dockerfile at repo root).
# Result: single memos binary with the web frontend embedded, port 5230.

FROM --platform=$BUILDPLATFORM node:24-alpine AS web
WORKDIR /web
RUN corepack enable
COPY package.json pnpm-lock.yaml ./
RUN --mount=type=cache,target=/root/.pnpm-store pnpm fetch
COPY . .
RUN CI=true pnpm build

FROM --platform=$BUILDPLATFORM golang:1.27.4-alpine AS backend
WORKDIR /src
RUN apk add --no-cache git ca-certificates
RUN git clone --depth 1 https://github.com/uupduck/memos.git repo
WORKDIR /src/repo
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY --from=web /web/dist ./server/frontend/dist
ARG TARGETOS TARGETARCH
RUN commit_sha=$(git rev-parse --short HEAD) && \
    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -trimpath \
      -ldflags="-s -w -X github.com/usememos/memos/internal/version.Version=26.12.8-dev.${commit_sha:0:7} -X github.com/usememos/memos/internal/version.Commit=${commit_sha} -extldflags '-static'" \
      -tags netgo,osusergo \
      -o memos ./cmd/memos

FROM alpine:3.21
RUN apk add --no-cache tzdata ca-certificates su-exec && \
    addgroup -g 10001 -S nonroot && adduser -u 10001 -S -G nonroot -h /var/opt/memos nonroot && \
    mkdir -p /var/opt/memos /usr/local/memos && chmod -R 777 /var/opt/memos
COPY --from=backend /src/repo/memos /usr/local/memos/memos
COPY --from=backend --chmod=755 /src/repo/scripts/entrypoint.sh /usr/local/memos/entrypoint.sh
USER root
WORKDIR /var/opt/memos
ENV TZ="UTC" MEMOS_PORT="5230"
EXPOSE 5230
ENTRYPOINT ["/bin/sh", "-c", "host=$(echo \"$MEMOS_DSN\" | sed -n 's|.*@\\([a-zA-Z0-9.-]*\\):.*|\\1|p'); until getent hosts \"$host\" >/dev/null 2>&1; do echo \"waiting for db host $host\"; sleep 2; done; export MEMOS_PORT=\"${MEMOS_PORT:-$PORT}\"; exec /usr/local/memos/memos"]
