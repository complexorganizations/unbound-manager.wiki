```
FROM golang:latest
WORKDIR /go/src/unbound-manager
COPY . .
RUN go get -v /go/src/unbound-manager
RUN go build /go/src/unbound-manager
CMD ["unbound-manager -validation=false"]
```
`docker build -t unbound-manager .`

`docker run -it --rm --name unbound-manager-running unbound-manager`