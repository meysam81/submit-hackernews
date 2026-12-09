<h1 align="center">submit-hackernews</h1>

<p align="center">
  <strong>Submits a link to Hacker News from a shell, a container or a GitHub Actions workflow, by logging in with your own account and filling in the submit form.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/submit-hackernews/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/submit-hackernews/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/submit-hackernews/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/submit-hackernews?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/submit-hackernews?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/submit-hackernews"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="go.mod"><img alt="Go version" src="https://img.shields.io/github/go-mod/go-version/meysam81/submit-hackernews?logo=go&logoColor=white&style=flat-square"></a>
  <a href="action.yml"><img alt="GitHub Action" src="https://img.shields.io/badge/GitHub-Action-2088FF?logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/submit-hackernews/pkgs/container/submit-hackernews"><img alt="Distroless image" src="https://img.shields.io/badge/image-distroless-2496ED?logo=docker&logoColor=white&style=flat-square"></a>
  <a href="#verify-the-image"><img alt="Image signed with cosign" src="https://img.shields.io/badge/signed-cosign-5b3cc4?logo=sigstore&logoColor=white&style=flat-square"></a>
</p>

Hacker News has no API for submitting a story: the [official one](https://github.com/HackerNews/API)
only reads. To post from a script, a scheduled job or a blog's publish workflow, something has to
log in and drive the submit form like a browser. This does that: it logs in, reads the hidden
anti-CSRF fields off the submit form, posts the story, and exits non-zero if Hacker News refused it.

It is one static Go binary, shipped as a GitHub Action, a container image and release archives.
The command line is the whole interface:

```text
$ submit-hackernews --help
NAME:
   submit-hackernews - Submit a link to Hacker News

USAGE:
   submit-hackernews [global options]

GLOBAL OPTIONS:
   --title string, -t string     title of the submission [$HACKERNEWS_TITLE]
   --url string, -u string       URL of the submission [$HACKERNEWS_URL]
   --username string, -U string  Hacker News username [$HACKERNEWS_USERNAME]
   --password string, -p string  Hacker News password [$HACKERNEWS_PASSWORD]
   --verbose                     enable verbose logging (request/response details) [$VERBOSE]
   --help, -h                    show help
   --version, -v                 print the version
```

That is the real output, shortened by dropping the `VERSION` block.

## Quick start

You need a Hacker News account. Put the credentials in the environment rather than on the command
line, where other users of the machine can see them in the process list:

```sh
export HACKERNEWS_USERNAME=your_username
read -rs HACKERNEWS_PASSWORD && export HACKERNEWS_PASSWORD

docker run --rm -e HACKERNEWS_USERNAME -e HACKERNEWS_PASSWORD \
  ghcr.io/meysam81/submit-hackernews:v<version> \
  --title "The title of your post" --url "https://example.com/post"
```

This submits for real. On success it logs `submitted link to Hacker News` and exits `0`. Any
failure prints `error: ...` and exits `1`.

## Use it

### GitHub Actions

```yaml
jobs:
  submit-hackernews:
    runs-on: ubuntu-latest
    steps:
      - uses: meysam81/submit-hackernews@v<version>
        with:
          username: ${{ secrets.HACKERNEWS_USERNAME }}
          password: ${{ secrets.HACKERNEWS_PASSWORD }}
          title: The title of your post
          url: https://example.com/post
```

Pin a release tag such as `v1.1.1`, not `v1`: the `v1` git tag still points at a 2024 commit, not
at the current Go version. The Action builds its image from this repository's `Dockerfile` on every
run, so it needs a Linux runner with Docker.

| Input      | Required | Default | Meaning                                            |
| ---------- | -------- | ------- | -------------------------------------------------- |
| `username` | yes      |         | Hacker News username.                              |
| `password` | yes      |         | Hacker News password. Keep it in a secret.         |
| `title`    | yes      |         | Title of the submission.                           |
| `url`      | yes      |         | URL of the submission.                             |
| `verbose`  | no       | empty   | Set to `true` to log request and response details. |

### Container image

`ghcr.io/meysam81/submit-hackernews` is built on
[distroless static](https://github.com/GoogleContainerTools/distroless), runs as a non-root user and
exists for `linux/amd64` only. Tags are `v<version>`, `v<major>`, `v<major>.<minor>` and `latest`.
Pin a release in anything you rely on: `latest` is also pushed by every CI build of `main`, so it
is not guaranteed to be the newest release.

### Binary

Each [release](https://github.com/meysam81/submit-hackernews/releases/latest) has an archive per
platform named `submit-hackernews_<os>_<arch>`, as `.tar.gz` (`.zip` on Windows), for `linux`,
`darwin` and `windows` on `amd64` and `arm64`, plus `checksums.txt`:

```sh
submit-hackernews --title "The title of your post" --url "https://example.com/post"
```

## Configuration

Every option is a flag with an environment-variable fallback. There are no defaults, and an empty
value counts as missing.

| Flag         | Short | Environment variable  | Required | Meaning                                     |
| ------------ | ----- | --------------------- | -------- | ------------------------------------------- |
| `--title`    | `-t`  | `HACKERNEWS_TITLE`    | yes      | Title of the submission.                    |
| `--url`      | `-u`  | `HACKERNEWS_URL`      | yes      | URL of the submission.                      |
| `--username` | `-U`  | `HACKERNEWS_USERNAME` | yes      | Hacker News username.                       |
| `--password` | `-p`  | `HACKERNEWS_PASSWORD` | yes      | Hacker News password.                       |
| `--verbose`  |       | `VERBOSE`             | no       | Log request and response details to stderr. |

The password is never logged, but `--verbose` does print the title, the URL and, when a submission
fails in a way the tool does not recognise, the first kilobyte of Hacker News's reply.

## Limits

It logs in with your own account and password; there is no token or OAuth. Hacker News can refuse a
submission, and the tool turns these replies into an error: an expired form token, a rate limit
("too fast"), a request to validate, a failed login, and a link already submitted. A duplicate
can also come back as a redirect to the existing item, which the tool counts as success. It decides
a submission worked by where Hacker News redirects to, so treat that as a best-effort check. Each
request times out after 30 seconds.

Automating posts may also break Hacker News's own rules. Its
[guidelines](https://news.ycombinator.com/newsguidelines.html) say "please don't automate posting".
Read them before you schedule anything.

## Verify the image

Release images are signed with [cosign](https://docs.sigstore.dev/cosign/system_config/installation/)
by this repository's `ci` workflow, without a long-lived key:

```sh
cosign verify ghcr.io/meysam81/submit-hackernews:v<version> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/meysam81/submit-hackernews/.github/workflows/ci.yml@refs/heads/main
```

## Contributing and security

Bug reports and fixes are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). The tool handles your
Hacker News password, so please report vulnerabilities privately, as [SECURITY.md](SECURITY.md)
describes.

## License

[Apache-2.0](LICENSE).

---

If submit-hackernews saved you a manual step, a [star](https://github.com/meysam81/submit-hackernews)
helps other people find it.
