# bovax

Use bovax when you want decimal sep on locale identifiers to fail loudly in CI instead of quietly in production.

Decimal sep checks for locale identifiers (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Script subtags like zh-Hant matter more than region for Chinese. That alone justifies a check. Add the fact that BCP 47 tags use hyphens while POSIX locales use underscores.

## Quick start

```sh
python -m bovax sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Number formatting swaps comma and period between locales.
- Sorting order depends on locale, not on code point order.
- Plural rules vary: some languages have six plural forms.
- Fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/tahuq/bovax
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[OK] bovax locale=1 script subtags like zh-Hant matter more than region for Chin
[OK] bovax locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] bovax locale=3 number formatting swaps comma and period between locales
[FIXABLE] bovax locale=4 sorting order depends on locale, not on code point order
[WARN] bovax locale=5 plural rules vary: some languages have six plural forms
[OK] bovax locale=6 fallback chains decide what a user sees when a translation i
[WARN] bovax locale=7 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
