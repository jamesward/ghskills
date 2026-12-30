# ghskills

An [MCP](https://modelcontextprotocol.io/) server that serves the [Agent Skills](https://agentskills.io) of any public GitHub repository with a `skills/` directory, through the MCP Skills extension (`io.modelcontextprotocol/skills`). It's written in [Blood](https://github.com/anomalyco/blood) on [blood-mcp](https://github.com/jamesward/blood-mcp).

The URL's path names the repository:

| Path | Skills from |
|---|---|
| `/<owner>/<repo>` | the default branch |
| `/<owner>/<repo>/<ref>` | a branch or a tag (`feature/x` works; a branch wins over a tag of the same name) |

For example, `http://localhost:8080/jamesward/skills` serves `skill://jamesward/skills/zen-of-james/SKILL.md` and the rest of [jamesward/skills](https://github.com/jamesward/skills).

- Each directory under `skills/` that holds a `SKILL.md` is a skill, served as `skill://<owner>/<repo>/<path>/SKILL.md` with every file beneath it. Owner and repository are in lower case. The last part of the path is the skill's `name`, even when its directory is called something else.
- A skill that breaks the Agent Skills or MCP rules (no description, a description over 1024 characters, more than 512 files or 16 MiB) is left out, and the log says why. The others are served.
- Symbolic links aren't followed, so a linked skill or a `skills/` that is itself a link isn't served.

## Caching and refresh

- The first request for a repository fetches its `skills/` directory over git's smart HTTP protocol ([blood-githttp](https://github.com/jamesward/blood-githttp)): the commit, its root tree, then the trees and files under `skills/` and nothing else. The files are kept on disk and the parsed skills in memory. A restart serves from the disk.
- A branch, the default one included, is checked every `REFRESH_SECONDS` while it's in use (a request in the last hour), and fetched again only when its commit moved. One not used for longer is checked when it's next asked for. A tag is never checked again.
- When GitHub can't be reached, the skills already here are served. When a repository, branch or `skills/` directory is gone, so are its skills.
- The least recently used repositories are dropped past the memory and disk limits.

## Errors

| Status | When |
|---|---|
| `404` | No such public repository, branch or tag, or no skills in it. Remembered for a minute. |
| `422` | `skills/` holds more than 16 MiB or 5000 files |
| `429` | The client has had its `CLIENT_FETCH_BUDGET` of uncached repositories fetched; one comes back every 10 minutes / `CLIENT_FETCH_BUDGET` |
| `502` | GitHub can't be read, and nothing is cached |
| `503` | Too many requests are waiting for fetches (8 wait, 2 fetch at once) |

## Running

```bash
blood run ghskills.main                    # http://localhost:8080/
blood build ghskills.main -o bin/ghskills
```

| Variable | Default | |
|---|---|---|
| `PORT` | `8080` | |
| `CACHE_DIR` | `/tmp/ghskills` | The disk cache. One process at a time may use it. |
| `REFRESH_SECONDS` | `300` | How often a branch in use is checked (at least 10) |
| `DISK_CACHE_MB` | `1024` | Each file and directory counts as at least 4 KiB. |
| `MEMORY_CACHE_MB` | `128` | |
| `CLIENT_FETCH_BUDGET` | `30` | Uncached repositories a client may have fetched at once, and per 10 minutes after that; `0` for no limit |
| `LOG_LEVEL` | `INFO` | |

In a browser, `/` says how to add a repository's skills to Claude Code, Claude, VS Code, Kiro and opencode, and a repository's own URL (such as `/anomalyco/blood`, or `/anomalyco/blood/<ref>`) lists its skills with the same steps filled in for it. `GET /health` answers `200` with counts of the cached repositories.

See [AGENTS.md](AGENTS.md) for the build, tests and deployment.
