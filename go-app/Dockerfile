FROM golang:1.18-alpine

WORKDIR /app

COPY . .

RUN go mod init go-app && go build -o main .

CMD ["./main"]

