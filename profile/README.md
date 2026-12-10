# hoardDB

hoardDB is a distributed database: storage shaped by how you access your data. You pick the store that matches how you access it (a queue, a stack, a map, an ordered map, a priority queue or a blob), and every user, order or device keeps its own.

## Start

Build the server and the command-line tool from [hoarddb-server](https://github.com/hoarddb/hoarddb-server), then start the server. It needs no configuration and asks you to choose a root password:

```bash
go build -o hoarddb-server ./cmd/server && go build -o hoarddb ./cmd/cli
./hoarddb-server
```

In a second terminal, connect and make a bucket whose documents each carry their own stack:

```text
$ ./hoarddb -insecure -user admin -password
[h]oardDB> create database app
[h]oardDB> use app
[h]oardDB [app]> create bucket User { Name string, Photos lifoStore }
```

## Repositories

| Repository | Holds | Use it when |
|---|---|---|
| [hoarddb-server](https://github.com/hoarddb/hoarddb-server) | the server and the `hoarddb` command-line tool | you run hoardDB |
| [hoarddb-go](https://github.com/hoarddb/hoarddb-go) | the Go driver | your program is in Go |
| [hoarddb-node](https://github.com/hoarddb/hoarddb-node) | the Node.js driver, in TypeScript | your program is in JavaScript or TypeScript |
| [hoarddb-python](https://github.com/hoarddb/hoarddb-python) | the Python driver | your program is in Python |
| [hoarddb-wire](https://github.com/hoarddb/hoarddb-wire) | the wire format as a Go package, and the shared test vectors | you write or test a driver |
| [hoarddb-bson](https://github.com/hoarddb/hoarddb-bson) | a Go library for BSON | you need BSON in Go |

The server is licensed under the Business Source License 1.1. The drivers, hoarddb-wire and hoarddb-bson are licensed under Apache-2.0.
