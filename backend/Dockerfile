FROM golang:1.22-alpine AS builder

WORKDIR /app
COPY go.mod ./
# Download might complain without go.sum, but it's okay, tidy will fix it.
# Actually, just copy everything and tidy:
COPY . .
RUN go mod tidy
RUN go build -o main ./cmd/server

FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/main .
EXPOSE 8080
CMD ["./main"]
