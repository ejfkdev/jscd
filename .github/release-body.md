**jscd @VERSION@** — reverse bytenode-compiled `.jsc` (V8 code cache) back to JavaScript.
Static parsing: no patched V8, no Node runtime, no subprocesses.

### What's new in 0.3.5

- **Stub markers are now greppable.** v0.3.4 emitted incomplete-function stubs as comments, which
  the cure AST layer strips — so users couldn't find them. Stubs now use a string-literal statement
  (`function f() { "[jscd] … body omitted"; }`) that survives optimization. On the real issue #4
  bundle the final output now contains all 50 `[jscd]` markers.
- **~4× faster decompilation core.** Scope resolution ran the layout probe twice per scope and
  deep-cloned scope name tables on every lookup. The cache now uses `Rc<Scope>`, and for V8 13+
  (unambiguous layout) the redundant second probe is skipped: `render_all` **33 s → 8.6 s**,
  byte-identical output. Ambiguous legacy layouts (e.g. V8 9.0) still probe both, matrix unchanged.
- Real issue #4 bundle end-to-end: **391 s (v0.3.3) → 84 s (v0.3.4) → ~68 s (v0.3.5)**.
- Verified: **1,144 pass / 0 fail / 8 skip** across 32 Node lines × 36 fixtures + **160 whole
  scripts**, 71 cargo tests, clippy clean; the other five real files are byte-identical.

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