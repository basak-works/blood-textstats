<div align="center">

![blood-textstats banner](docs/banner.png)

# 🩸 blood-textstats

**A tiny native text counter written in [Blood](https://github.com/anomalyco/blood)** —
lines, words, characters, bytes and longest line, from a file or stdin.

![Blood](https://img.shields.io/badge/Blood-0.0.26%20pre--alpha-E11D48?style=for-the-badge)
![Tests](https://img.shields.io/badge/tests-7%20passing-22C55E?style=for-the-badge)
![Native](https://img.shields.io/badge/native%20binary-162%20KB-0F172A?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/dependencies-none-F59E0B?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-2563EB?style=for-the-badge)

[Demo](#-demo) · [Quick start](#-quick-start) · [Usage](#-usage) · [How it works](#-how-it-works) · [Tests](#-tests) · [Honest limits](#-honest-limits)

</div>

---

## 🎬 Demo

Real output from the built binary — including UTF-8 text where **chars (24) ≠ bytes (25)**
because `é` is one character but two bytes:

![textstats live demo](docs/demo.png)

```console
$ ./textstats sample.txt
textstats: sample.txt
  lines        6
  words        34
  chars        200
  bytes        200
  longest line 45
```

> ✅ Cross-checked against GNU `wc -l -w -m -c -L sample.txt` → `6 34 200 200 45`. Exact match.

## ✨ Why this project?

[Blood](https://github.com/anomalyco/blood) is a brand-new systems language from
Anomaly (the team behind OpenCode): native + WebAssembly compilation, compile-time
ownership checking with no garbage collector, and effects/failures declared in
function signatures. It is **early pre-alpha** — so instead of a toy `hello world`,
this repo is a small *real* CLI that exercises the parts a beginner actually meets:

| Blood idea | Where it shows up here |
|---|---|
| `needs { … }` effect rows | `run()` declares `Env`, `Fs`, `Stdio` — no hidden I/O |
| `fails { … }` + `?` | `IoError` / `Malformed` propagate instead of panicking |
| `provide { std.sys.Host }` | `main()` wires the host services at the root |
| Ownership by default | `analyze(text)` borrows; nothing is cloned |
| Built-in `test` blocks | 7 tests live next to the code they test |
| String interpolation | `"$label"`, `"${s.lines}"` in the report formatter |

## 🚀 Quick start

**1. Install Blood** (Linux x86-64 with Clang 16+, or macOS 15+ on Apple Silicon):

```bash
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version   # blood 0.0.26
```

**2. Clone, test, build, run:**

```bash
git clone https://github.com/basak-works/blood-textstats.git
cd blood-textstats
blood test --release        # 7 tests
blood build -o textstats    # native binary
./textstats sample.txt
```

## 🧭 Usage

```console
$ ./textstats --help
usage: textstats [FILE]
  Count lines, words, chars, bytes and the longest line.
  With no FILE, read UTF-8 text from stdin.
```

| Command | What happens | Exit code |
|---|---|---|
| `./textstats sample.txt` | Count a UTF-8 file | `0` |
| `cat notes.md \| ./textstats` | Count stdin (labelled `<stdin>`) | `0` |
| `./textstats --help` | Print usage | `0` |
| `./textstats a b` | Usage to stderr | `2` |
| `./textstats missing.txt` | `blood failure: std.sys.IoError` | `1` |

**Counting rules** (deliberately simple, and locked in by tests):
words are runs of non-whitespace · a final line without `\n` still counts ·
CRLF endings don't inflate the longest line · `chars` counts Unicode code points,
`bytes` counts UTF-8 bytes.

## 🔬 How it works

```mermaid
flowchart LR
    A["📄 file arg<br/>or stdin"] --> B["std.sys.Fs.read_text<br/>std.sys.Stdio.read_all_bytes"]
    B --> C["analyze(text)<br/>one pass over text.chars()"]
    C --> D["Stats { lines, words,<br/>chars, bytes, longest }"]
    D --> E["format_stats()<br/>→ stdout"]
```

The whole program is one readable file — [`main.blood`](main.blood) (130 lines
including tests). `analyze()` is a pure function, so every counting rule is
unit-tested without touching the filesystem.

## 🧪 Tests

```console
$ blood test --release
ok listed=0 picked=7 executed=7 passed=7 failed=0 skipped=0 refused=0
```

| # | Test | Guards against |
|---|---|---|
| 1 | empty text is all zeros | off-by-one on empty input |
| 2 | simple two-line text | basic line/word/char counts |
| 3 | last line without a newline | dropping the final line |
| 4 | extra whitespace | inventing words from spaces/tabs |
| 5 | `héllo` — chars vs bytes | confusing code points with UTF-8 bytes |
| 6 | CRLF line endings | `\r` inflating line length |
| 7 | format is stable | accidental output-format changes |

Finish gate also passes clean: `blood check` ✅ · `blood lint` (0 findings) ✅ · `blood build` ✅

## ⚠️ Honest limits

- **Blood is early pre-alpha** (0.0.26, first released 22 Dec 2026): no backward
  compatibility before 1.0, the ownership checker has known gaps, and its
  crypto/TLS are unaudited. This project is for learning and evaluation — **not production**.
- Input must be valid UTF-8; invalid bytes fail with `std.Malformed` instead of being guessed at.
- One file at a time, no flags yet. Reading the whole input into memory is fine
  for notes and source files, not for multi-GB logs.

## 🗺️ Roadmap

- [ ] `--json` output for scripting
- [ ] Multiple files with a totals row (like `wc`)
- [ ] Average word length + reading-time estimate
- [ ] Re-verify on each Blood release and note breaking changes

## 📁 Project layout

```text
blood-textstats/
├── main.blood      # the whole program + its 7 tests
├── package.blood   # Blood package manifest
├── sample.txt      # demo input (matches the screenshots)
└── docs/
    ├── banner.png  # README banner
    └── demo.png    # terminal demo, real output
```

## 📄 License

MIT © 2026 [basak-works](https://github.com/basak-works) — see [LICENSE](LICENSE).

<div align="center">

*Built while learning Blood 0.0.26 · verified on Ubuntu 24.04 (x86-64, Clang 23)*

</div>
