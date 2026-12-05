**jscd @VERSION@** — reverse bytenode-compiled `.jsc` (V8 code cache) back to JavaScript.
Static parsing: no patched V8, no Node runtime, no subprocesses.

### What's new in 0.3.4

- **Real production bundles now decompile successfully.** On a real Electron 37 / V8 13.8 app
  (6.95 MB, 12,735 functions), v0.3.3 still produced 0 bytes: a handful of functions with
  incomplete reconstruction tripped the whole-file syntax gate and discarded everything.
  jscd now validates **each function** structurally (bracket balance) and semantically
  (`await`/`yield` must carry `async`/generator marking); an incomplete function is emitted as a
  clearly-commented stub while the rest are kept. That bundle now yields **12,685 intact functions**
  (50 stubs), passes `node --check`, and the other five files are unchanged. Reported in
  [issue #4](https://github.com/ejfkdev/jscd/issues/4).
- **~4.7× faster on large files.** `prune_dead_phis` rescanned every line for each phi variable
  (O(phis×lines), 272 s on a 14.5 MB output); it now tallies all phi occurrences in a single pass
  (2.6 s). Total time on the real bundle dropped from **391 s to ~83 s**.
- **async header safety net** for V8 13.8 shapes where `await` sits inside try/loop or class
  methods and the async flag was missed.
- Verified: **1,144 pass / 0 fail / 8 skip** across 32 Node lines × 36 fixtures plus **160 whole
  scripts**, 70 cargo tests, clippy clean.

### Install

```sh
brew install ejfkdev/tap/jscd                                        # macOS / Linux
scoop bucket add ejfkdev https://github.com/ejfkdev/scoop-bucket && scoop install jscd   # Windows
cargo binstall jscd                                                  # anywhere with Rust (cargo-binstall)
npm install -g @ejfkdev/jscd                                         # any platform with Node 18+
winget install --id ejfkdev.jscd -e                                  # Windows (once the manifest is merged)
```

Or take a bare binary straight from this release (no archive, no installer — the file *is* the
executable):

| file | platform | build notes |
| --- | --- | --- |
| `jscd-@VERSION@-linux-amd64` | Linux x86_64 | static (musl) |
| `jscd-@VERSION@-linux-arm64` | Linux arm64 | glibc, cross-built |
| `jscd-@VERSION@-macos-arm64` | macOS (Apple Silicon) | |
| `jscd-@VERSION@-macos-amd64` | macOS (Intel) | |
| `jscd-@VERSION@-windows-amd64.exe` | Windows x86_64 | |
| `jscd-@VERSION@-windows-arm64.exe` | Windows arm64 | |

Linux and Windows builds are UPX-compressed (`--best --lzma`, best effort — a build
whose UPX step fails is still uploaded uncompressed). macOS binaries are not: UPX
does not support Mach-O.

### Quick start

```bash
chmod +x jscd-@VERSION@-linux-amd64
./jscd-@VERSION@-linux-amd64 app.jsc                 # decompile one file to stdout
./jscd-@VERSION@-linux-amd64 dist/                  # dist/**.jsc -> dist-out/**.js
./jscd-@VERSION@-linux-amd64 help decompile          # per-subcommand help, with examples
```

### Verify it yourself

```bash
./jscd-@VERSION@-linux-amd64 info app.jsc                    # header + detected Node/V8 version
./jscd-@VERSION@-linux-amd64 --verify app.jsc -o app.js      # output must pass `node --check`
```

Supported Node/V8 versions, the fixture list and how the test numbers are produced
(32 Node.js lines × 36 behavior fixtures, whole-script diffs, the sample corpus, Electron 20–45) are
documented in the README's **Verification** section.

<!-- GitHub's automatically generated release notes are appended below this description. -->