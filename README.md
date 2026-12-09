> **Moved.** This guard is now `bailey` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# bailey

**A file server that proves — in CI — path traversal escapes a naive root and is confined by the safe one.**

Serve files from a directory by joining a user-supplied path to a root and
opening it, and `../../etc/passwd` walks straight out. `bailey` shows the
traversal **reading a secret outside the web root**, then shows the safe server
confining every request — both on every push.

```
naive serve(root, "../secret.txt")      ─► reads the out-of-root secret   → LEAK (the risk)
safe serve(root, "../secret.txt")        ─► Blocked                         → CONFINED
safe serve(root, "../../../../etc/passwd")─► Blocked                         → CONFINED
safe serve(root, "/etc/passwd")          ─► Blocked (absolute)              → CONFINED
safe serve(root, "index.html" / "assets/logo.txt") ─► served                → OK
```

## How it works

[`bailey.py`](bailey.py):

- **`serve_safe`** — rejects absolute paths, joins the request to the root, then
  `realpath`-resolves the result (collapsing `..` and following symlinks) and
  requires the final path to be the root itself or a descendant
  (`target == root or target.startswith(root + os.sep)`). Anything that resolves
  outside is refused. Resolving *after* joining is the key: it defeats `..`
  sequences and symlink escapes that string-matching misses.
- **`serve_unsafe`** — the naive join-and-open, included only to demonstrate the
  leak in the tests; named to stand out as dangerous.

## Run it

Requires Docker.

```bash
bash tests/run_traversal.sh
```

Expected tail:

```
 bailey path traversal: 6 passed, 0 failed
```

## Layout

```
bailey.py              serve_safe (realpath-confined) + serve_unsafe (the demo)
tests/test_bailey.py   the two-way proof (leak demonstrated, then confined; legit files served)
tests/run_traversal.sh runs it in a pinned Python image
.github/workflows/     CI: the traversal proof + shellcheck
```

## Limits (what this does and does not prove)

- **Resolve, then compare — don't sanitise strings.** Stripping `../` is
  bypassable (`....//`, encodings, symlinks). bailey resolves the real final
  path and checks containment, which is the robust approach; the string-matching
  version is exactly the bug it demonstrates.
- **Decode before you check.** A web framework typically URL-decodes the path
  before it reaches this layer; if yours does not, decode first, because
  `..%2f` becomes `../` only after decoding. bailey operates on the already
  -decoded path.
- **This confines reads to a directory; it is not access control.** Being inside
  the root does not mean the caller is allowed to read a given file — enforce
  authorization separately (and keep secrets out of the served tree entirely).
- **It is a reference primitive.** A real static server also handles range
  requests, content types, caching and directory listings; bailey isolates the
  one decision that most often goes wrong.

## License

MIT — see [LICENSE](LICENSE).
