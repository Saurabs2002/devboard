# Single-stage: build and run the Go binary from the same golang image.
# (No multi-stage yet — slimming the final image comes later in the course.)
# syntax=docker/dockerfile:1

FROM golang:1.22-alpine AS build
WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/devboard-backend .

# Keep the runtime small; this Alpine image includes a shell and utilities.
FROM alpine:3.21
RUN addgroup -S app && adduser -S -D -H -u 10001 -G app app
WORKDIR /app

COPY --from=build --chown=app:app /out/devboard-backend ./devboard-backend

USER 10001:app
EXPOSE 8080
ENTRYPOINT ["./devboard-backend"]