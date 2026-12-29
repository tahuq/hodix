# hodix

hodix validates monetary amounts for half count and reports problems in a stable, sortable format.

Half count checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/hodix/releases) and [wiki](https://github.com/tahuq/hodix/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/hodix
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m hodix sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## The problem

Floating-point arithmetic cannot represent most decimal cents exactly. That alone justifies a check. Add the fact that currencies have different minor units: JPY has none, KWD has three.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Rounding rules (half-even vs half-up) change totals.
- A symbol like $ is shared by many currencies.
- ISO 4217 codes change when currencies are redenominated.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[WARN] hodix amount=1 floating-point arithmetic cannot represent most decimal cent
[OK] hodix amount=2 currencies have different minor units: JPY has none, KWD has
[OK] hodix amount=3 splitting an amount three ways must place the leftover cent 
[WARN] hodix amount=4 rounding rules (half-even vs half-up) change totals
[OK] hodix amount=5 a symbol like $ is shared by many currencies
[WARN] hodix amount=6 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hodix only handles half count for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
