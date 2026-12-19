# eaphammer-ng agent notes

Lint: `ruff check eaphammer-ng eaphammer-ng-tui` (config in ruff.toml,
line-length 110). Must pass clean before committing.
Compile check: `python3 -m py_compile eaphammer-ng eaphammer-ng-tui`.

Style: %-style string formatting throughout (not f-strings) - keep it.
Python stdlib only - no pip dependencies.

Never commit: certs/ (private keys), loot/ (captured credentials),
run/, logs/, portal/ - all gitignored.
