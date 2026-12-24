# gusix

gusix is a Python utility that inspects locale identifiers for missing keys issues and returns a precise exit code.

gusix - missing keys for locale identifiers, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/gomyx/gusix
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gusix sample.locale
```

From code:

```python
from main import run

code = run(["--write", "sample.locale"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N locales |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Number formatting swaps comma and period between locales. On top of that, fallback chains decide what a user sees when a translation is missing.

## What it catches

- Plural rules vary: some languages have six plural forms.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Sorting order depends on locale, not on code point order.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my locale identifiers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on locale identifiers

Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese.

## Sample output

```
gusix [note] locale #1: number formatting swaps comma and period between locales
gusix [pass] locale #2: fallback chains decide what a user sees when a translation i
gusix [pass] locale #3: plural rules vary: some languages have six plural forms
gusix [pass] locale #4: BCP 47 tags use hyphens while POSIX locales use underscores
gusix [pass] locale #5: sorting order depends on locale, not on code point order
gusix [note] locale #6: script subtags like zh-Hant matter more than region for Chin
gusix [note] locale #7: number formatting swaps comma and period between locales
gusix [note] locale #8: fallback chains decide what a user sees when a translation i
gusix [pass] locale #9: plural rules vary: some languages have six plural forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
