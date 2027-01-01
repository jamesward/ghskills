# ghskills

An MCP server, written in Blood on [blood-mcp](https://github.com/jamesward/blood-mcp), that serves the Agent Skills in the `skills/` directory of any public GitHub repository, at `/owner/repo` or `/owner/repo/<branch or tag>`. [README.md](README.md) describes the paths, caching, errors and settings.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section). For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the MCP servers in `.mcp.json`; read the relevant ones before working.

## MCP

`skills`, `blood-skill` and `heroku-ops` (a read-only view of the production app's status, logs and releases), in `.mcp.json` (enabled in `.claude/settings.json`) and `.kiro/settings/mcp.json`. In Claude Code their tools may be deferred: load them with ToolSearch.

## Build, Test & Dev Workflow

```bash
blood pkg fetch && blood check && blood lint && blood test && blood build ghskills.main -o bin/ghskills
```

- `PORT=18080 CACHE_DIR=/tmp/ghskills-dev bin/ghskills` serves it. It reads GitHub.
- Tests need `git` but no network or Docker: `git_tests.blood` serves repositories it makes on disk over loopback with `git upload-pack` (`githttp.testing`, a test dependency); `server_tests.blood` runs the store and the whole server over loopback with a stand-in for GitHub. The server itself doesn't need `git`.
- The server for each path is chosen by blood-mcp's `mcpx.Servers`. Fix protocol bugs in blood-mcp, with a test there, then run `blood pkg update mcpx` here.

| File | What |
|---|---|
| `main.blood` | Settings and wiring |
| `target.blood` | A request's path to a repository and ref, checked strictly |
| `git.blood` | Refs, and the files under `skills/`, through blood-githttp |
| `loader.blood` | Files to the skills that can be served |
| `store.blood` | The memory and disk caches, and refreshing |
| `budget.blood` | What one client may have fetched |
| `site.blood` | `mcpx.Servers`, the routes beside MCP's, the request log |
| `home.blood` | The page at `/` |
| `repo_page.blood` | The page a browser gets at a repository's MCP URL, or why there's none |
| `setup.blood` | The steps for each agent, from the agents' docs, on both pages; the stylesheet |
| `log.blood` | JSON log lines |

Things to keep true:

- Repositories are untrusted. Names and refs are checked before they reach a URL; only `skills/` is fetched (blood-githttp's `read_subtree`); only regular and executable files are kept, never symbolic links or submodules; a tree entry that could lead out of the directory is refused, by githttp and again by `safe_path`; the loader reads only regular files (`lstat`); file counts are capped before blobs are fetched, and bytes while they arrive.
- An error that means "not there" drops the cached skills, and any other keeps serving them, so `git_failure` must not take an outage for a missing repository.
- A repository's page prints commands to paste into a shell, and a branch may be named `$(reboot)`. Build its URLs with `Target.path`, which percent-encodes the ref, and names with `server_name`.
- MCP and the page share a URL: blood-mcp answers a `GET` that asks for `text/event-stream`, and `RepoPages` the rest, on the workers.
- Requests don't copy a repository's files. The memory cache keeps each repository's skills twice: whole, and without their files' bytes (`mcpx.Skill.without_contents`, counted in `memory_bytes`). A request's server gets the second (`Store.find`), with `endpoint` set to the `Target.key`; `resources/read` of a skill file then comes to `ghskills.SkillFiles`, which copies that one file out of the cache by `ctx.endpoint` (`Store.read`). So a request holds kilobytes plus at most one file (under `MAX_SERVED_BYTES`), whatever the repository's size. Each read's request runs `Store.find` first, which loads the repository again if it left memory; only one dropped between the two finds the file missing.

## Hostile input

Anyone can put anything in a public repository, and anyone can call the server. Keep:

- `loader.blood`: a `SKILL.md` over 256 KiB isn't parsed (`mcpx` refuses frontmatter over 64 KiB, or over 256 KiB once its YAML aliases are expanded); all skills together hold at most 16 MiB (`MAX_SERVED_BYTES`, also what is fetched) and 10,000 files (nested skills serve a file more than once), measured before anything is copied.
- `store.blood`: the entry just loaded stays in memory whatever its size (else `find` reloads it forever), and a refused request leaves no entry.
- `main.blood`: request bodies are at most 64 KiB (`MAX_BODY`).
- Disk: a snapshot counts a 4 KiB block for each file and directory as well as its contents (`store.blood` `disk_cost`), and a `skills/` directory whose files need more than 5,000 directories isn't written (`git.blood` `max_dirs`).
- Safe as reviewed: ref, owner and path parsing; the HTML pages' escaping and headers; symbolic links and tree names; pack and zlib limits in blood-githttp.

Bounded since in the libraries: blood-mcp's sessions and streams (`mcpx.HttpConfig.sessions`, defaults, and `max_streams_per_client`, which counts clients by the last `X-Forwarded-For` hop: `trusted_proxies: 1`, for Heroku's router), and the path bytes blood-githttp lists (`githttp.Limits`, counted in `max_total_bytes`).

Bounded since in ghskills: what each request copies of a repository's skills (above; `server_tests.blood` measures it).

## Production

Deployed to the Heroku app `ghskills` at `ghskills.jamesward.dev`; pushes to `main` deploy it. The page at `/` shows the URL from the `Host` and `X-Forwarded-Proto` headers, so it needs no setting. For Heroku:

- Buildpack: `https://github.com/jamesward/buildpack-blood`. `Procfile`: `web: bin/ghskills`. No `git` is needed at run time.
- HTTPS to GitHub goes through pkg/tls's pure-Blood `tls.Unaudited`, provided once in `main` (before Blood 0.0.27 pkg/http used the same code without naming it). The tests serve git over plain HTTP and provide `tls.Disabled`.
- Heroku blocks io_uring, so the reactors run on epoll there (pkg/http falls back by itself).
- A dyno's disk is emptied when it restarts, so there the disk cache only helps while the dyno runs.
- Logs are one JSON object per line on stdout (`ghskills.JsonLog`), with `request_id` from `X-Request-ID` on the request's line and on those of a fetch it caused.
- The guard is a budget on the only costly work, fetching a repository that isn't cached: a token bucket per client (the last `X-Forwarded-For` hop, by `mcpx.forwarded_ip`) from pkg/ratelimit, `CLIENT_FETCH_BUDGET` at once and one back every 10 minutes / `CLIENT_FETCH_BUDGET`, else `429`. At most 8 requests wait for fetches at once, and 2 of them fetch from GitHub (`StoreConfig.max_fetching`), each holding no response or inflated pack over twice `MAX_SERVED_BYTES` (`git.blood` `limits_of`).
- `log-runtime-metrics` is on.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine. heroku-ops also fires it for production incidents.

## Exceptions

- No scanner-probe detection or client flagging: there's no guard library for Blood, and a probe costs only a `404`.
- `ghskills.JsonLog` and `log_line`, not pkg/log's `log.Stderr` (`.Json`): that writes to standard error, as `ts`, `msg`, a lower-case `level` and the fields nested under `fields`; ours keeps the stdout lines with top-level `request_id` that the Heroku logs are searched by.
- `ghskills.level_named`, not pkg/log's `log.Filter.Spec.parse(..).default_level`, which reads the same: depending on `log` means granting it `Clock`, `Fs` and `Stdio` for a level name.
- `ghskills.Store`, not pkg/cache's `cache.Loading` or `cache.Lru`: it keeps snapshots on disk across restarts, refreshes branches but never tags, keeps serving on an outage but drops a repository that's gone, charges the budget only for a miss that isn't on disk, and bounds the fetches from GitHub.
- `ghskills.safe_path`, not `std.path.is_normalized`, which allows absolute paths, a leading `..` and `.`; nor blood-githttp's `githttp.Path.parse` (`is_safe_segment`), the same rule: it checks again what githttp returns, so it mustn't share githttp's code.
- `loader.blood` builds skills with `mcpx.skill`, not pkg/mcp's `mcp.skills`: that refuses the file names with spaces and non-ASCII letters that repositories have (blood-mcp keeps its own for this).
- `ghskills.ref_ok` adds to `git.refs.is_safe_ref_name` what `git check-ref-format` refuses and it allows: `@`, `@{`, a segment ending `.lock`, a leading `-`, over 244 bytes.
