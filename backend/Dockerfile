# Single-stage: build and run the Go binary from the same golang image.
# (No multi-stage yet — slimming the final image comes later in the course.)
# syntax=docker/dockerfile:1

FROM dhi.io/golang:1.26-dev AS build
WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build \
    -trimpath -ldflags="-s -w" \
    -o /out/devboard-backend .

FROM dhi.io/static:20230311
COPY --from=build /out/devboard-backend /devboard-backend
EXPOSE 8080
ENTRYPOINT ["/devboard-backend"]
