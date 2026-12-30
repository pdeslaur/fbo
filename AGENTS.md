# Working on fbo

Rules for coding agents and people. The [README](README.md) explains the layout, and how images and packages are built, signed, published and updated.

## Check the Go tools

The Go module is in `tools/`, not at the root. You need git, Go at the version in [`tools/go.mod`](tools/go.mod), and a C compiler for the race detector.

CI runs these on every pull request. Run them from `tools/`:

```sh
gofmt -l .                                                              # must print nothing
go mod tidy -diff
go vet ./...
go run honnef.co/go/tools/cmd/staticcheck@v0.8.2 ./...
go run golang.org/x/tools/gopls@v0.24.0 check $(git ls-files '*.go')    # must print nothing
go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...
go test -race ./...
```

`gofmt -l` and `gopls check` exit zero even when they find a problem, so read their output. `git ls-files` skips new files until you `git add` them.

[`.github/workflows/ci.yaml`](.github/workflows/ci.yaml) is the source for these commands and the tool versions. [`.chainguard/ci/tools.yaml`](.chainguard/ci/tools.yaml) mirrors it. When you change one, update the other and this list.

## Change a package

A published version-epoch is [never replaced](README.md#package-repository), so a changed package needs a new one. In the directory's `melange.yaml`:

- **The version changes:** set `package.epoch` to 0.
- **Any other file or setting changes:** increment `package.epoch`. This covers every file in the directory, such as a script the package installs, except those below.
- **Only `*.md` or `apko*.yaml` files change:** leave the epoch alone. They aren't part of the package.

The `changes` job of [`build.yaml`](.github/workflows/build.yaml) fails a pull request that changes a package whose version-epoch is already published. The daily [update workflow](README.md#updates) sets the epoch itself.

The `package` job of `build.yaml` has the commands that build and test a package.

## Add an image directory

- [ ] `<directory>/melange.yaml` builds the package. If it has no `git-checkout` step, give it the [`update-*` vars](tools/cmd/melange-update/README.md) that find new releases.
- [ ] `<directory>/apko.yaml` defines the image `<directory>`. Each `apko-<suffix>.yaml` defines another, `<directory>-<suffix>`.
- [ ] `<directory>/README.md` documents the images.
- [ ] The image table in [`README.md`](README.md) has a row for the directory.
- [ ] The `foreach` list in [`.chainguard/ci/packages.yaml`](.chainguard/ci/packages.yaml) has two entries for the directory, one for `x86_64` and one for `aarch64`.

The build and update workflows find the directory by its `melange.yaml`, so they need no change. Nothing fails if you forget the table row or the `foreach` entries.
