# nixar

A small web framework that adds routing, middleware and a few response helpers on top of Go's standard `net/http`, packaged together with a Nix flake (a package, a project template and a NixOS module).

Languages: English | [日本語](README.ja.md)

> [!NOTE]
> **Status (December 2026)**
> This is a personal learning project. Development stopped in December 2025 and no further updates are planned.
> It is not meant for production use. As listed under "Known limitations", it lacks much of what a real framework provides.

## About this repository

### How it was made
- I started it in November 2025 to serve my own portfolio site (it was first called `mywebfw`).
- Most of the code was put together by copying and pasting what came out of back-and-forth conversations with ChatGPT. I did not design and write every line myself.
- In December 2025 I split the framework out of the portfolio, named it `nixar`, and added a `nix flake init` template and a NixOS module.
- On 22 December 2025 I replaced the portfolio code with a sample app and added tests and a README. That was the last code change.

### Size
- The framework itself (`framework/`, excluding tests) is about 280 lines and has no dependencies outside the Go standard library.
- There are three tests: path-parameter routing, wildcard routing, and the no-cache headers on static files.

### What was checked (9 December 2026, x86_64-linux)
- `go vet ./...` and `go test ./...` pass
- `nix build` and `nix flake check` (which runs the tests) pass
- With the sample server running, `/`, `/about`, `/api/hello`, `/health` and `/static/style.css` return 200
- The template unpacked with `nix flake init -t` builds with `nix build` (checked with nixpkgs pinned to the same revision as this repository's `flake.lock`)
- The NixOS module was only checked at evaluation time. Whether the service actually starts on a machine or VM was not tested

## How it works
`App` implements `http.Handler`, so it can be passed straight to `http.ListenAndServe`. A request goes through these steps:

1. `App.ServeHTTP` wraps the middleware registered with `Use` around the router to build a handler chain. Middleware registered first ends up outermost. The chain is rebuilt on every request.
2. It creates a `Context` holding the response writer, the request and the path parameters, and calls the head of the chain.
3. At the innermost end, the router walks the routes in the order they were registered and calls the handler of the first route whose HTTP method and path both match. If none match, it returns 404.
4. Paths are compared segment by segment, split on `/`. `:name` matches one segment and `*name` matches everything after it; the matched value is available as `ctx.Param("name")`.
5. Any existing `http.Handler` can be registered as a nixar handler by wrapping it with `WrapHTTPHandler`. Static file serving is just the standard `http.FileServer` called this way.

On the Nix side:

- `packages.default`: builds the sample server with `buildGoModule` and bundles its HTML and static files under `share/nixar/`.
- `templates.default`: `nix flake init -t github:tenelol/nixar` unpacks a minimal app that imports nixar as a Go module.
- `nixosModules.nixar`: runs the sample server as a systemd service.

## Usage

> [!IMPORTANT]
> The flake only supports `x86_64-linux`. `nix run` / `nix build` do not work on macOS and other systems (the Go module itself does).

### Start from the template (Nix)
```bash
mkdir myapp
cd myapp
nix flake init -t github:tenelol/nixar
nix run
```

### Use as a Go module
```bash
go get github.com/tenelol/nixar
```

```go
package main

import (
	"log"
	"net/http"

	"github.com/tenelol/nixar/framework"
)

func main() {
	app := framework.NewApp()
	app.Use(framework.Logging())

	app.Get("/", func(ctx *framework.Context) {
		ctx.JSON(http.StatusOK, map[string]any{"hello": "nixar"})
	})

	app.Get("/users/:id", func(ctx *framework.Context) {
		ctx.JSON(http.StatusOK, map[string]string{"id": ctx.Param("id")})
	})

	staticHandler := http.StripPrefix("/static/", framework.Static("static"))
	app.Get("/static/*filePath", framework.WrapHTTPHandler(staticHandler))

	log.Fatal(http.ListenAndServe(":8080", app))
}
```

The whole API:

| API | What it does |
| --- | --- |
| `app.Get` / `Post` / `Put` / `Delete` / `Handle` | Register a route |
| `app.Use` | Register middleware (app-wide) |
| `ctx.Param` / `ctx.Query` / `ctx.QueryDefault` | Read path parameters and query values |
| `ctx.JSON` | Write a JSON response |
| `ctx.HTMLFile` | Serve an HTML file with caching disabled (no template rendering) |
| `framework.Logging` | Middleware that logs method, path and duration |
| `framework.Static` | Static file handler with no-cache headers |
| `framework.WrapHTTPHandler` / `WrapHTTPHandlerFunc` | Wrap a standard `http.Handler` / `http.HandlerFunc` |

### Sample server in this repository
```bash
nix run        # run
nix build      # build
nix develop    # dev shell (go, golangci-lint, air, Node.js 22)
```

Flags:
- `--port` (default: `8080`)
- `--pages-dir` (default: `apps/simple`)
- `--static-dir` (default: `static`)

### NixOS module
```nix
{
  inputs.nixar.url = "github:tenelol/nixar";

  outputs = { self, nixar, nixpkgs, ... }: {
    nixosConfigurations.my-host = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        nixar.nixosModules.nixar
        {
          services.nixar.enable = true;
          services.nixar.port = 8080;
        }
      ];
    };
  };
}
```

Options: `enable`, `package`, `user`, `group`, `port`, `workingDir`, `extraArgs`, `openFirewall`. See the working-directory issue under "Known limitations".

## Known limitations

### Framework
- A request with the wrong HTTP method gets 404, not 405.
- `HEAD` requests do not match `GET` routes and get 404.
- Routes are checked in registration order and the first match wins. For example, if `/users/:id` is registered before `/users/me`, the `/users/me` handler is never called.
- A trailing slash is ignored (`/users/42/` also matches `/users/:id`).
- Middleware can only be applied to the whole app. There are no route groups or per-route middleware.
- There is no request-body handling (such as JSON binding), no error handling, and no panic recovery.
- `Logging()` does not record the status code.
- `Static()` always disables caching (a development-oriented choice). Because it uses the standard `http.FileServer` as is, requesting a directory shows a file listing.
- There are two functions that write JSON, `ctx.JSON` and `framework.JSON`, which were never consolidated.
- There are no release tags, so `go get` resolves to a date-based pseudo-version.

### Nix
- The flake is hard-coded to `x86_64-linux`.
- The template's `go.mod` points to an older nixar commit (`f125699`), not the latest one.
- The template has no `flake.lock`, so it uses whatever `nixos-24.05` is at the time of `nix flake init`.
- The NixOS module does not create its working directory (default `/var/lib/nixar`). Unless it is created some other way, the service will most likely fail to start (not tested on a real machine).
- The NixOS module's `openFirewall` defaults to `true`, so enabling the service opens the port.
- The deprecated flake output `defaultPackage` is still there.

### Sample server
- It calls `http.ListenAndServe` without any timeouts.

## Repository layout
- `framework/` the framework
- `cmd/server/` sample server entry point
- `apps/simple/` sample HTML and API handler
- `static/` static files for the sample server
- `template/` `nix flake init` template (Go + Nix flake)

## License
MIT. See `LICENSE`.
