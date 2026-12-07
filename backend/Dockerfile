# Single-stage: build and run the Go binary from the same golang image.
# (No multi-stage yet — slimming the final image comes later in the course.)
FROM golang:1.22-alpine

WORKDIR /app

# Download deps first for better layer caching.
COPY go.mod go.sum ./
RUN go mod download

# Build the binary.
COPY . .
RUN CGO_ENABLED=0 go build -o devboard-backend .

# Run as a non-root user.
RUN adduser -D -u 10001 app && chown -R app:app /app
USER app

EXPOSE 8080
ENTRYPOINT ["./devboard-backend"]


# FROM golang:1.24.13-alpine AS build

# WORKDIR /app

# # Download dependencies separately so source changes don't invalidate this layer.
# COPY go.mod go.sum ./
# RUN go mod download && go mod verify

# COPY . .
# RUN CGO_ENABLED=0 GOOS=linux go build \
#     -trimpath \
#     -buildvcs=false \
#     -ldflags="-s -w" \
#     -o /out/devboard-backend .

# # Minimal runtime image; include CA roots for outbound TLS connections.
# FROM scratch AS runtime

# COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
# COPY --from=build --chown=10001:10001 /out/devboard-backend /devboard-backend

# USER 10001:10001
# EXPOSE 8080
# ENTRYPOINT ["/devboard-backend"]
