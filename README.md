# go-github-analyzer

![CI](https://github.com/sunnat-acm/go-github-analyzer/actions/workflows/ci.yml/badge.svg)
![Go](https://img.shields.io/badge/Go-1.23+-00ADD8?logo=go&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A GitHub repository insights API backed by the GitHub public API.

## Features

- Functional HTTP REST API
- Context-aware upstream requests with timeouts
- Structured JSON responses
- Health and not-found endpoints
- Unit tests and GitHub Actions CI
- MIT licensed

## Requirements

- Go 1.23 or newer

## Installation

```bash
git clone https://github.com/sunnat-acm/go-github-analyzer.git
cd go-github-analyzer
go mod download
```

## Configuration

Copy `.env.example` if the project declares environment variables:

```bash
cp .env.example .env
export PORT=8080
```

## Run

```bash
go run .
```

The API will be available at `http://localhost:8080`.

## API Examples

```bash
curl http://localhost:8080/health
curl http://localhost:8080/
```

## Test

```bash
go test ./...
go vet ./...
go build ./...
```

## License

MIT License - see [LICENSE](LICENSE).
