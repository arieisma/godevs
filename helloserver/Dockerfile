
# Stage 1: Build Go application
FROM golang:1.23-alpine AS builder

WORKDIR /app

COPY go.mod ./
COPY server.go ./

RUN go build -o helloserver server.go

# Stage 2: Run application
FROM alpine:3.21

WORKDIR /app

COPY --from=builder /app/helloserver .

EXPOSE 8080

CMD ["./helloserver", "-addr", ":8080"]
