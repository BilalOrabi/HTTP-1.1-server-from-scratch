# HTTP/1.1 Server from Scratch (Go)

A from-scratch implementation of the **HTTP/1.1 protocol** and a concurrent TCP server written in **Go** directly over raw `net` sockets—without using Go's `net/http` server package.

This project demonstrates low-level network programming, incremental byte-stream parsing, finite state machines, chunked transfer encoding, HTTP trailers, reverse proxying, and graceful server shutdown.

---

## ✨ Features

- **Concurrent Raw TCP Server (`internal/server`)**: Accepts TCP connections on a raw `net.Listener` and handles each connection concurrently in its own goroutine, with thread-safe `atomic.Bool` shutdown state and graceful `SIGINT`/`SIGTERM` termination.
- **Incremental Streaming Request Parser (`internal/request`)**: Parses HTTP/1.1 requests incrementally from any `io.Reader` across arbitrary chunk boundaries (starting from an 8-byte buffer with dynamic growth) using a finite state machine:
  `Initialized → ParsingHeaders → ParsingBody → Done`.
- **RFC-Compliant Header Parser (`internal/headers`)**: Validates header field-name token characters, normalizes keys to lowercase, merges duplicate headers with comma separation, and handles CRLF (`\r\n`) framing.
- **State-Enforced Response Writer (`internal/response`)**: Guarantees valid HTTP/1.1 wire ordering (`StatusLine → Headers → Body → Trailers`) for `200 OK`, `400 Bad Request`, and `500 Internal Server Error` responses.
- **Chunked Transfer Encoding & HTTP Trailers**: Streams responses using `Transfer-Encoding: chunked` and appends trailing headers (`X-Content-SHA256` and `X-Content-Length`) after the terminating `0\r\n` chunk.
- **Streaming Reverse Proxy**: Proxies `/httpbin/*` routes to `https://httpbingo.org/` in 1 KB chunks while computing a live SHA-256 digest sent in HTTP trailers.
- **Binary Media Serving**: Serves binary `video/mp4` content on `/video`.
- **Low-Level TCP & UDP Utilities**: Includes standalone `tcplistener` and `udpsender` binaries for experimenting with raw transport-layer traffic.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    Client["Client (curl / Browser)"] -->|Raw TCP :42069| Listener["server.Serve (net.Listen)"]
    Listener -->|Goroutine per conn| ReqParser["request.RequestFromReader\n(Streaming FSM)"]
    ReqParser -->|"RequestLine + Headers + Body"| Handler["HTTP Handler\n(cmd/httpserver)"]
    Handler -->|"Proxy /httpbin/*"| Upstream["httpbingo.org"]
    Handler --> RespWriter["response.Writer\n(State-Enforced FSM)"]
    RespWriter -->|"Status + Headers + Chunked Body + Trailers"| Client
```

---

## 📁 Project Structure

```text
.
├── cmd/
│   ├── httpserver/main.go       # Main HTTP/1.1 server (:42069), routes, proxy & graceful shutdown
│   ├── tcplistener/main.go      # Raw TCP listener that parses & prints incoming HTTP requests
│   └── udpsender/main.go        # Interactive UDP client sending messages to localhost:42069
├── internal/
│   ├── headers/
│   │   ├── headers.go           # Case-insensitive RFC token-validated header parser
│   │   └── headers_test.go      # Unit tests for header parsing
│   ├── request/
│   │   ├── request.go           # Streaming HTTP/1.1 request-line, header & body parser
│   │   └── request_test.go      # Unit tests for chunked & full request parsing
│   ├── response/
│   │   ├── status_line.go       # HTTP/1.1 status line formatting (200, 400, 500)
│   │   ├── headers.go           # Default response headers builder
│   │   └── writer.go            # State-machine response writer (fixed, chunked & trailers)
│   └── server/
│       └── server.go            # Concurrent TCP server lifecycle & connection handler
├── go.mod
└── go.sum
```

---

## 🚀 Getting Started

### Prerequisites

- **Go** (1.22+ recommended; see `go.mod`)
- `curl` or `nc` (netcat) for testing HTTP/TCP/UDP traffic

### Run the HTTP/1.1 Server

```bash
go run ./cmd/httpserver
```

The server starts listening on **port `42069`** and shuts down gracefully on `Ctrl+C` (`SIGINT` / `SIGTERM`).

### Available Endpoints

| Route | Behavior |
| :--- | :--- |
| `/` | Returns `200 OK` HTML response |
| `/myproblem` | Returns `500 Internal Server Error` HTML response |
| `/httpbin/<path>` | Streams upstream response from `https://httpbingo.org/<path>` using `Transfer-Encoding: chunked` with `X-Content-SHA256` and `X-Content-Length` trailers |
| `/video` | Serves binary `video/mp4` from `assets/vim.mp4` |

### Example Requests

```bash
# Standard HTML response
curl -i http://localhost:42069/

# 500 Internal Server Error response
curl -i http://localhost:42069/myproblem

# Inspect raw Chunked Transfer Encoding and HTTP Trailers (X-Content-SHA256, X-Content-Length)
curl -i --raw http://localhost:42069/httpbin/stream/3
```

---

## 🛠️ Companion Networking Tools

### Raw TCP Request Inspector
Listens on `:42069` and prints parsed HTTP request lines and headers directly from incoming TCP connections:
```bash
go run ./cmd/tcplistener
```

### Interactive UDP Sender
Sends line-by-line UDP datagrams from `stdin` to `localhost:42069`:
```bash
go run ./cmd/udpsender
```

---

## 🧪 Running Tests

Unit tests cover streaming request parsing (including small chunk sizes) and RFC header validation using [`stretchr/testify`](https://github.com/stretchr/testify):

```bash
go test -v ./...
```
