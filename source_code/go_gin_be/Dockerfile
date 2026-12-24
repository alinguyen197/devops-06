FROM golang:1.26.2-alpine AS builder

WORKDIR /app

# tải thư viện
COPY go.mod .
COPY go.sum .
RUN go mod download
# build source code
COPY . .
# dấu chấm là folder app
RUN go build -o /app/dist/server . 

FROM alpine:latest 

WORKDIR /app

COPY --from=builder /app/dist/server .

CMD ["./server"]

# docker build -t go-image .
# docker run -d -p 8001:8080 --name go-gin --env-file=.env go-image