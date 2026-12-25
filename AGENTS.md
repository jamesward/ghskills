# ghskills

An MCP server, written in Blood on [blood-mcp](https://github.com/jamesward/blood-mcp), that serves the Agent Skills in the `skills/` directory of any public GitHub repository, at `/owner/repo` or `/owner/repo/<branch or tag>`. [README.md](README.md) describes the paths, caching, errors and settings.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section). For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the `skills` MCP server; read the relevant ones before working.

## MCP

`skills`, in `.mcp.json` (enabled in `.claude/settings.json`) and `.kiro/settings/mcp.json`. In Claude Code its tools may be deferred: load them with ToolSearch.

## Build, Test & Dev Workflow

```bash
blood pkg fetch && blood check && blood lint && blood test && blood build ghskills.main -o bin/ghskills
```

- `PORT=18080 CACHE_DIR=/tmp/ghskills-dev bin/ghskills` serves it. It reads GitHub.
- Tests need `git` but no network or Docker: `git_tests.blood` serves repositories it makes on disk over loopback with `git upload-pack` (`githttp.testing`, a test dependency); `server_tests.blood` runs the store and the whole server over loopback with a stand-in for GitHub. The server itself doesn't need `git`.
- `blood-lint.json` allows `unwired_export`: lint reports the fetched `mcp` package's public API, which this program doesn't all use.
- The server for each path is chosen by blood-mcp's `mcp.Servers`. Fix protocol bugs in blood-mcp, with a test there, then run `blood pkg update mcp` here.

| File | What |
|---|---|
| `main.blood` | Settings and wiring |
| `target.blood` | A request's path to a repository and ref, checked strictly |
| `git.blood` | Refs, and the files under `skills/`, through blood-githttp |
| `loader.blood` | Files to the skills that can be served |
| `store.blood` | The memory and disk caches, and refreshing |
| `budget.blood` | What one client may have fetched |
| `site.blood` | `mcp.Servers`, the routes beside MCP's, the request log |
| `home.blood` | The page at `/` |
| `repo_page.blood` | The page a browser gets at a repository's MCP URL, or why there's none |
| `setup.blood` | The steps for each agent, from the agents' docs, on both pages; the stylesheet |
| `log.blood` | JSON log lines |

Things to keep true:

- Repositories are untrusted. Names and refs are checked before they reach a URL; only `skills/` is fetched (blood-githttp's `read_subtree`); only regular and executable files are kept, never symbolic links or submodules; a tree entry that could lead out of the directory is refused, by githttp and again by `safe_path`; the loader reads only regular files (`lstat`); file counts are capped before blobs are fetched, and bytes while they arrive.
- An error that means "not there" drops the cached skills, and any other keeps serving them, so `git_failure` must not take an outage for a missing repository.
- A repository's page prints commands to paste into a shell, and a branch may be named `$(reboot)`. Build its URLs with `Target.path`, which percent-encodes the ref, and names with `server_name`.
- MCP and the page share a URL: blood-mcp answers a `GET` that asks for `text/event-stream`, and `RepoPages` the rest, on the workers.
- Every request copies its repository's skills out of the memory cache, so memory use follows `workers` times the size of a repository.

## Production

Deployed to the Heroku app `ghskills` at `ghskills.jamesward.dev`; pushes to `main` deploy it. The page at `/` shows the URL from the `Host` and `X-Forwarded-Proto` headers, so it needs no setting. For Heroku:

- Buildpack: `https://github.com/jamesward/buildpack-blood`. `Procfile`: `web: bin/ghskills`. No `git` is needed at run time.
- Heroku blocks io_uring, so the reactors run on epoll there (pkg/http falls back by itself).
- A dyno's disk is emptied when it restarts, so there the disk cache only helps while the dyno runs.
- Logs are one JSON object per line on stdout (`ghskills.JsonLog`), with `request_id` from `X-Request-ID` on the request's line and on those of a fetch it caused.
- The guard is a budget on the only costly work, fetching a repository that isn't cached: `CLIENT_FETCH_BUDGET` per client (the last `X-Forwarded-For` hop) in 10 minutes, then `429`. At most 8 requests wait for fetches at once.
- `log-runtime-metrics` is on.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.

## Exceptions

- No scanner-probe detection or client flagging: there's no guard library for Blood, and a probe costs only a `404`.
