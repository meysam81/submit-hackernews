# Contributing

Thanks for looking. submit-hackernews is a small project with one maintainer, so a little
coordination saves both of us time.

- **Bugs:** open an issue with what you ran, what you expected and what happened. Leave your
  password out. A fix is welcome as a pull request.
- **Features:** open an issue first. Not every idea fits, and it is better to find out before you
  write the code.
- **Security:** never in a public issue. See [SECURITY.md](SECURITY.md).

## Build and test

You need the Go version in `go.mod`.

```sh
go build ./...
go test -race -count=1 ./...
go vet ./...
gofmt -l .
```

The tests run against a local fake server, so they never contact Hacker News. Please keep it that
way: do not point a test, or your own experiments, at a real account.

## How the code is laid out

| Path                    | What it holds                                                           |
| ----------------------- | ----------------------------------------------------------------------- |
| `main.go`               | Flags and environment variables, argument checks, login then submit.    |
| `internal/hackernews`   | The client: cookie jar, login, reading the submit form, posting it.     |
| `internal/logger`       | A small zerolog wrapper, so verbose mode is one switch.                 |
| `action.yml`            | The GitHub Action: builds the root `Dockerfile` and maps inputs to env. |
| `Dockerfile`            | Builds the binary from source `FROM scratch`. Used by the Action.       |
| `Dockerfile.goreleaser` | The published image: distroless, binary copied in by GoReleaser.        |

## Pull requests

- Keep a pull request to one change, with tests for what it changes.
- Hooks are configured in `.pre-commit-config.yaml` (gofmt, go vet, golangci-lint, gitleaks,
  actionlint, commitlint). CI runs the formatting, `go mod tidy`, lint, vet, build and test checks.
- Write commit messages as [Conventional Commits](https://www.conventionalcommits.org)
  (`fix: ...`, `feat: ...`): releases and the changelog are generated from them.

## License

By contributing you agree that your contribution is licensed under the
[Apache License 2.0](LICENSE), the license of this project.
