# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

While the major version is 0, a minor bump may change behaviour a previous
version had. Those changes are listed under **Changed** with what they affect.

## [Unreleased]

## [0.4.3] - 2026-12-03

### Fixed

- The `codex-exec` backend works again. The Codex backend now validates
  `--output-schema` in strict mode, where every property must be listed in
  `required`. The optional `revised_prompt` field broke that rule, so every
  `codex-exec` run failed with HTTP 400 (`invalid_json_schema`) before it drew
  anything (codex-cli 0.172.0). The field is removed. Nothing read it.
- A failed `codex-exec` run now reports the backend's error. Codex writes it to
  stdout as a `turn.failed` event, and subpixel reported only stderr, which
  holds startup lines such as "Reading additional input from stdin...".

### Security

- `cross-spawn` 7.1.2 fixes command injection when spawning batch files on
  Windows. It is a transitive dependency of `@modelcontextprotocol/sdk`.
  `sharp` 0.35.6, `vitest` 5.1.2, and `@types/node` 26.6.11 are updated in the
  lockfile. `npm audit` reports no known vulnerabilities.

## [0.4.2] - 2026-11-11

Dependency refresh only. No code changed. The vulnerable packages are all
transitive dependencies of `@modelcontextprotocol/sdk`, and their fixed
releases are inside the ranges it already allows. A fresh install gets them.
This release exists so that `npx subpixel` and other cached installs resolve
the dependency tree again.

### Security

- `body-parser` 2.4.0 fixes a denial of service through trailing bytes after a
  compressed request body (CVE-2026-111181).
- `fast-uri` 3.1.9 fixes scheme spoofing, host confusion, scheme injection, and
  path equivalence in reference normalization (CVE-2026-110306,
  CVE-2026-110180, CVE-2026-110725, CVE-2026-110095).
- `ip-address` 10.7.6 fixes quadratic-time matching of an IPv6 zone identifier
  (CVE-2026-111997).
- `@modelcontextprotocol/sdk` 1.32.2, `qs` 6.17.1, and `zod` 4.6.7 are updated
  in the lockfile. `npm audit` reports no known vulnerabilities.

## [0.4.1] - 2026-10-06

Dependency floors only. No code changed. The lockfile does not ship to
installers, so a fresh install of 0.4.0 could still resolve dependency
releases with published advisories. This release raises the floors so it cannot.

### Security

- **`@modelcontextprotocol/sdk` now requires `^1.32.1`.** Releases 1.12.0
  through 1.30.1 have an OAuth client that could send credentials to an
  authorization server chosen by the MCP server.
- **The `sharp` peer dependency now requires `^0.35.5`.** Earlier releases bundle
  a librsvg affected by CVE-2026-96889. An install that already has an older
  sharp now gets a peer-dependency warning.
- Development and transitive dependencies are updated, including `proxy-addr`
  2.0.8, `fast-uri` 3.1.8, and `ip-address` 10.7.3. `npm audit` reports no
  known vulnerabilities.

## [0.4.0] - 2026-09-18

Gives an agent the controls it needs to spend less, and works through what the
process hands to whoever is on the other end of it. The themes are asking the
cache a question instead of paying to learn the answer, bounding how much can be
spent at once, and confining what a file on disk is allowed to make the tool do.

### Security

- **A sidecar can no longer replay a reference image from outside the project.**
  `<image>.json` records the reference images a generation used, and `spx regen`
  read those paths back and uploaded them again. A sidecar travels with its image
  out of a pull request, a cache, or a colleague's directory, so the paths in one
  are not necessarily paths the person running `regen` chose. They are now
  resolved against the sidecar and confined to the project the image lives in.
  The project root is found by walking up from the **image**, not from the shell,
  so a sidecar still replays from any working directory. A reference outside it is
  refused with an error that says to copy the file into the project or pass
  `--image` explicitly.
- **`doctor` over MCP no longer returns the ChatGPT account id or absolute
  paths.** The CLI report is written for a person looking at their own machine;
  the same object was handed to whatever model the host runs. `accountId` is not a
  credential but it is a stable identifier for a paying account, and the paths
  carry the user's name and the shape of their disk. The MCP view drops the
  account id and reduces paths to basenames, which keeps the whole diagnosis and
  withholds only the address. That covers the free-text fields too: both the auth
  problem and the install problem are built out of paths, so masking the path
  fields alone would have left the path in the sentence beside them.
- **`spx doctor` and `spx models` write through `redact()`.** Every other command
  in the CLI already did. `doctor` reads `auth.json` and reports what went wrong
  with it, which makes it the command with the most to spill, not the least.
- **MCP argument validation rejects names inherited from `Object.prototype`.**
  The gate used `key in schema.properties`, which is true for `constructor`,
  `toString`, `valueOf` and `__proto__`. `JSON.parse` delivers `__proto__` as an
  ordinary own property, so that one arrived from the wire. Nothing downstream
  spread the argument bag, so no live exploit was closed.
- **A `codex exec` child that emits `error` after forking is killed.** The
  provider resolved on the error and cleared its kill timer, leaving a live child
  that could still finish the generation and bill for it.
- **The filename slug no longer runs a backtracking-shaped regex over the
  prompt.** `slugify` trimmed `-+` anchored at the end of a string it had just
  built, which is the shape that backtracks polynomially. It only ever stayed
  harmless because the collapse above it cannot produce a double dash, and that is
  an invariant a later edit could break without noticing. The trim now matches a
  single dash. Slugs are unchanged; this removes the shape, not a behaviour.
- **`SECURITY.md` now states what `redact()` does not cover.** It masks the shapes
  subpixel's own credentials take. It is not a general secret scanner: it knows no
  third-party vendor prefixes, so a key pasted into a prompt is stored in the
  manifest as prompt text.

### Added

- **A cache hit says so on the progress line.** `cached` reached the caller only
  in the result object, which only `--json` publishes, so an agent watching
  progress saw a free hit and a paid generation render identically. `done`
  now carries it and reads `done (cached)` on both the CLI's stderr and an MCP
  progress notification.

- **`--cache-only` / `cache_only` asks the cache a question instead of spending.**
  Serve this request if it is already paid for, and exit **7** (`CACHE_MISS`)
  without spending if it is not. `CACHE_MISS` is an answer, not a breakage, in the
  same way `spx sync --check` reports drift, so a CI job can gate a build on
  whether its assets are covered. Bytes this project already paid for count as a
  hit even when they still need local work: a request whose raw generation is
  banked but whose crop failed last run is re-processed locally and reported as a
  hit, because serving it spends nothing.
- **`dry_run` on `generate_image` and `edit_image`.** Reports the backend chain,
  the driver model and where it came from, the effective prompt, the output
  directory and the cache key, then stops. No network call, no quota, nothing
  written. The key it reports is the key the real call looks up, so an agent can
  tell a hit from a miss without paying to find out. The planner takes no provider
  and has no argument that could carry one, so the zero-quota guarantee is a
  property of the signature rather than of a branch being correct.
- **`no_cache` on `generate_image` and `edit_image`.** Earlier releases withheld a
  cache bypass from agents on the grounds that an agent given one will use it. An
  agent that wants a different picture for the same prompt and has no bypass
  appends noise to the prompt instead, which spends exactly the same quota and
  leaves an entry under a prompt nobody will type again. It is not a retry: this
  tool banks the bytes it paid for before post-processing, so a call that failed
  after the image was drawn is often recovered by an ordinary retry at no cost,
  and `no_cache` skips those banked bytes too. `force` and `overwrite` stay out.
- **The MCP server bounds how many spending calls it runs at once.** Two by
  default, `mcp.concurrency` in the project config or `SUBPIXEL_MCP_CONCURRENCY`
  in the environment. Per-call concurrency bounds one batch; this bounds the
  process, which is the only thing that knows how many agents are talking to it.
  A queued call still gets its `job_id` at the cut-over, so the queue never holds
  a host's request open. Calls that cannot spend — `dry_run`, `cache_only`,
  `sync_assets` with `check`, and every read-only tool — never queue.

### Changed

- **`spx sync` sends its progress to stderr in every mode.** README: stdout
  carries the path of the written file and nothing else. The default mode put the
  per-asset lines on stdout, where a caller reading it to learn what was produced
  could not tell a progress line from an answer. `--json` already had this right.
- **`spx doctor` keeps `FAIL` for the rows that made it exit 1.** A missing
  `codex` binary, an editor without `spx init`, a zero-tool MCP server and a
  nearly-spent allowance all printed `FAIL` while the command exited 0. None of
  them stops an image being generated, so they print `warn` now, and an agent that
  greps `FAIL` sees only the reasons the exit code is non-zero.
- **`spx edit` no longer offers `--concurrency`.** It turns one image into one
  image; there was nothing for the number to do.
- **SSE parsing reads each chunk once** instead of rescanning the whole buffered
  line per chunk. The old shape was quadratic in the length of a line, so a large
  streamed response cost more the longer it got.
- **`writeImage` hashes the image once per write** rather than once per sibling
  name tried.
- **The bare-prompt shorthand needs more than one word.** `spx fox` was rewritten
  to `spx generate fox`, so a mistyped subcommand spent a generation instead of
  reporting a typo. A single word is now reported as an unknown command.
  `spx "a red fox"` is unchanged, and a genuinely one-word prompt is
  `spx generate fox`.

### Fixed

- **`--exact-size` no longer re-encodes JPEG and WebP at sharp's default
  quality.** Resizing an image the backend had already returned put it back
  through the encoder at whatever default sharp chose, so asking for an exact
  size silently cost quality on an image that had already been paid for. The
  requested quality is carried through the resize.
- **`spx icons` refuses an occupied destination before it builds the pack**,
  rather than after. The refusal came after the work, so a run that could never
  write its output still spent the time and memory to produce it.
- **The prompt reaches `codex exec` behind `--`.** `codex exec` has subcommands of
  its own, so a prompt of `review` ran the review subcommand, and `--image` is
  variadic, so a trailing positional could be absorbed into the file list. A
  prompt beginning with a flag reached the child's parser, which is where this
  provider's sandbox flags are decided.
- **The child's stderr is bounded, and read from the tail.** codex streams
  progress and reconnect lines there for as long as a run lasts, so the buffer
  grew with the run while only 500 characters were ever reported — and they were
  the first 500, which is whatever codex warned about on the way up rather than
  the reason the run failed.
- **A closed pipe ends the run quietly.** `spx generate ... | head -1` closed
  stdout under the process, and the next write raised an `error` event with no
  listener: a stack trace and exit 1 for a run that had already written the image
  and printed its path. Only `EPIPE` is swallowed.
- **`spx doctor` reads the quota of the project it was pointed at.** It resolved
  `.subpixel/quota.json` against `process.cwd()` and ignored the working directory
  it was given, so under MCP the quota section reported a directory that was not
  the project.

## [0.3.0] - 2026-09-16

Works through a UX and security review of 0.2.0. The themes are the filesystem
authority of an MCP tool, overwrite protection that covers a whole destination
rather than half of one, and telling a caller what actually happened.

### Security

- **Every path an MCP tool takes from an agent is confined to the project.**
  `out`, `out_dir`, `reference_images`, and `image` were resolved against the
  working directory and never checked, so `../../.ssh/id_rsa` was a readable
  reference and `../../../etc/cron.d/x.png` was a writable destination.
  `assets.yml` already had a containment check; `within()` and `realish()` moved
  to `core/fsx.ts` and every path site now calls the same one. `SECURITY.md`
  states the scope: a path from an agent is in scope, a path typed into a shell
  is not.
- **`spx init --dry-run` no longer prints the merged configuration file.** The
  preview was built by merging subpixel's entry into the user's existing config
  and serialising the result, so a dry run of `spx init claude` printed back
  every other MCP server's API keys. Each writer renders only subpixel's own
  entry now.
- **The sidecar is treated as half of the destination.** `writeManifest`
  replaced `<image>.json` unconditionally, and it ran after the image had
  landed: finding `hero.png` free was enough to claim it, and the run then
  destroyed a neighbouring JSON nobody passed `--overwrite` for. The slot is
  checked while the destination is still being chosen, and the manifest is then
  published with `link()`/`EEXIST` like the image beside it, so the only file it
  can replace is one it has just read and recognised as subpixel's. A slot that
  cannot be read at all — a directory, a permission error — is not an empty
  slot, and the run steps to a sibling name.

### Added

- `spx generate` reports progress on stderr. A multi-image run printed nothing
  until it finished. A TTY gets one rewritten line, a pipe gets one line per
  event, stdout stays the artifact paths and nothing else, and `--quiet`
  silences it.
- `--json` reports the variants that were written, the widths that were skipped,
  and a format redirect. The payload described only the primary image, so a
  caller consuming `spx generate --json` could not see which variant widths
  existed or that its requested format had been changed.

### Changed

- **`spx sync --check` reads the bytes back.** A cache-key match says the inputs
  are unchanged. It says nothing about the file, which a half-finished copy can
  truncate and an optimiser can rewrite while the sidecar beside it still
  matches. Every artifact is verified, the primary and each variant: a variant
  is a file nothing in the cache key describes, so existing was not evidence of
  being intact. `sync` itself deliberately does not, because it is about to
  consult the cache and write anyway. A sidecar written before this release
  records no digest per variant and is taken on trust rather than reported as
  drift.
- **Bad enum values and impossible dimensions are refused before a request is
  sent.** `--quality ultra` and `--format gif` reached the backend and came back
  as a provider error after the wait, and `--size 999999999x999999999` reached
  aspect-ratio arithmetic and threw a raw `RangeError`. The accepted values are
  declared once in `core/types.ts` and shared by the Commander options, the
  manifest validator, the MCP tool schemas, project config, and the `assets.yml`
  schema, so the five cannot drift. Dimensions are bounded at 16384.
- A reference image is refused at its `stat`, before it is read. The 12 MiB cap
  was applied to a buffer that was already resident, so the 3 GiB file someone
  pointed at by mistake was in the process before anything objected, and the
  objection was an allocation failure. The whole-request budget is threaded
  through the set, so the file that breaks the 32 MiB cap is named rather than
  reported as a grand total after every remaining file has been read.
- A JSONC configuration file is handed the exact entry to paste rather than
  pointed at `--force`. There is still no JSONC parser: the comments belong to
  the user and a round-trip would eat them.
- `spx sync --check` hashes its references instead of loading them.
  `referenceHashes` built a base64 data URL for a request body — a second copy
  of every file, a third longer than the first — and then read one field off the
  result. A check sends nothing anywhere, so all of it was discarded, once per
  reference per asset, on every run. The size caps still apply.
- `spx icons` packs the ICO from the PNGs it has already rendered.
  `buildIconPack` resized the source five times for the pack and three more for
  the ICO, two of them at 16 and 32 — sizes it had just written out. Eight
  resizes become six, and the ICO payloads are byte-identical to the files
  beside them.

### Fixed

- A partial `sync` over MCP no longer discards the report. When some assets
  synced and one failed, the server threw and the successful half of the report
  went with it. Error metadata travels on a `Symbol.for("subpixel.details")`
  property, so the report survives without collapsing the error taxonomy or the
  exit code the way wrapping would.

## [0.2.0] - 2026-09-15

### Added

- `spx init --only <ids>` writes a chosen subset of the harness targets instead
  of the whole default set. Every report line now names the id it wrote, so the
  vocabulary the flag takes is readable from a plain run.
- `spx init --global` configures a harness for every project rather than one
  repository: the skill to `~/.claude/skills`, the Claude Code MCP entry to
  `~/.claude.json`, and Cursor to `~/.cursor/mcp.json`. `AGENTS.md` has no
  user-scoped form and is reported as `unsupported`.
- `SECURITY.md`: a private advisory channel, and what subpixel touches — the
  credential file it reads, the redaction every log goes through, the two hosts
  the source talks to, and the filesystem writes that are in scope.

### Changed

- **`spx init` no longer writes the Claude Code MCP entry by default.** The
  skill and the server configured the same harness twice, and the server cost
  7392 bytes of tool schema in the model's context on every turn against a 4618
  byte skill. Ask for it with `--only claude-mcp`; a default run names the
  target it skipped. An entry already in a project's `.mcp.json` is untouched.
- The HTTP backend pins `reasoning_effort` to `low` rather than inheriting
  whatever the resolved model defaults to. Three of the five listed models
  default to `medium`, so a reorder of the Codex model cache could have raised
  the cost of a generation with no change here. The one forced
  `image_generation` call has nothing to buy with the extra effort.
- The etag refresh layer for the model catalogue is withdrawn. The captured
  `/models` endpoint answers a matching `If-None-Match` with 200 and the full
  360 KB body, so a conditional refresh does not exist to make; a stale cache
  stays reported rather than acted on, and `codex` rewrites it on its own
  staleness check anyway.
- The bundled fallback catalogue carries the slugs and priorities from the
  captured response. It was missing `gpt-6-astra`, which is priority 1.

### Fixed

- `spx init --force` copies the old bytes to `<name>.bak`, with the file's own
  mode, before writing a file it could not parse. Under `--global` the
  unparseable file is Claude Code's session state, and discarding it is not what
  the flag is for. The plan says so before it runs.
- `spx init` refuses to write a target that changed between the plan and the
  apply, reporting `stale` instead. Claude Code writes `~/.claude.json` while it
  runs, which is exactly when someone runs `spx init --global` from inside it.
  Re-running merges into what is there now.
- `spx init` keeps the mode of a file it merges into. Updating a 0600
  `~/.claude.json` handed it back at 0644 — one user's session state readable by
  every account on the machine, with nothing in the output to say so. A
  user-scoped file it creates is 0600 rather than whatever the umask gave.
- `spx init --dry-run` reports the size of a file over 16 KB instead of printing
  its contents. `--global --only claude-mcp` merges one entry into hundreds of
  kilobytes of session history, and the preview put all of it on stdout and into
  any log that captured the run.
- `spx init --only ''` and `--only ,` are a `ConfigError` naming the known
  targets. Both parsed to an empty list, which read as "no preference" and
  planned the default set — a malformed flag wrote more targets than the flag
  exists to narrow to.
- `spx doctor` no longer reports `.mcp.json` as pending on a machine whose
  default run will never write one.

### Documentation

- The README says where the `codex` CLI comes from, how the `npx` and `spx`
  spellings map onto each other, and which file "the project config" names. It
  no longer lists a `model` config key the loader has never accepted.
- The `/models` capture drops the TLS-interception procedure, which used a live
  subscription credential, in favour of `codex debug models` — the findings it
  produced are recorded in prose, and they were the part that mattered. Two
  unlisted model descriptors are no longer named.
- The `init` CLI reference stops counting `.mcp.json` among the files a plain
  run always writes, and names the `stale` outcome.

## [0.1.0] - 2026-09-15

Initial release.

[unreleased]: https://github.com/KingPin/SubPixel/compare/v0.4.3...HEAD
[0.4.3]: https://github.com/KingPin/SubPixel/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/KingPin/SubPixel/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/KingPin/SubPixel/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/KingPin/SubPixel/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/KingPin/SubPixel/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/KingPin/SubPixel/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/KingPin/SubPixel/releases/tag/v0.1.0
