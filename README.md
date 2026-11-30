<div align="center">

# ttMall

A starter Go web server for a mall (e-commerce) practice project, built on the CloudWeGo Hertz framework.

![Go](https://img.shields.io/badge/Go-1.23-00ADD8?logo=go&logoColor=white)
![Hertz](https://img.shields.io/badge/CloudWeGo-Hertz-1E6FFF)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

## Overview

ttMall is the starting point of a Go e-commerce practice project. Right now it is a
minimal "hello world" HTTP service built with [Hertz](https://github.com/cloudwego/hertz),
CloudWeGo's HTTP framework. The module path (`github.com/cloudwego/biz-demo/gomall/hello_world`)
follows the hello-world step of CloudWeGo's
[gomall](https://github.com/cloudwego/biz-demo/tree/main/gomall) demo.

## Features

- Hertz server created with `server.Default()`, which includes recovery middleware
- One route: `GET /hello` returns `Hello hertz!`

## Project Structure

```
ttMall/
├── main.go      # Hertz server with a single GET /hello route
├── go.mod       # Go module definition (Hertz v0.9.5)
├── go.sum       # Dependency checksums
├── LICENSE      # MIT
└── archive/     # Original IDE config, kept for reference
```

## Getting Started

Prerequisites: Go 1.23 or newer.

```bash
git clone https://github.com/xxmlucy/ttMall.git
cd ttMall
go run .
```

Hertz listens on port 8888 by default:

```bash
curl http://localhost:8888/hello
# Hello hertz!
```

## Tech Stack

- Go
- [CloudWeGo Hertz](https://github.com/cloudwego/hertz) (HTTP framework)

## Acknowledgments

- Forked from the original ttMall repository by Cecilia Deng.
- Based on the CloudWeGo Hertz / gomall hello-world example.
