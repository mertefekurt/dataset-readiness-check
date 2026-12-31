# dataset-readiness-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check dataset-readiness-check`. This repository is archived.

Review ML dataset manifests for split, leakage, label, and consent readiness.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `missing-consent` | high | Dataset usage rights are unclear | Document license, consent, or approved usage basis |
| `missing-split` | medium | Dataset split is incomplete | Create train, validation, and test splits |
| `label-uncertainty` | low | Label quality is uncertain | Record labeling method and review sample quality |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/dataset-readiness-check.git
cd dataset-readiness-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
labels unknown train only consent missing leakage possible
```

```bash
dataset-readiness-check examples/sample.txt
```

```text
# dataset-readiness-check report

Risk level: **high**
Risk score: `9`
Records scanned: `1`

## Findings

- **high** `missing-consent` in `line:1`: dataset usage rights are unclear
  Recommendation: Document license, consent, or approved usage basis.
- **medium** `missing-split` in `line:1`: dataset split is incomplete
  Recommendation: Create train, validation, and test splits.
- **low** `label-uncertainty` in `line:1`: label quality is uncertain
  Recommendation: Record labeling method and review sample quality.
```

A record that passes every check looks like this:

```text
train validation test splits documented labels reviewed consent recorded
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/dataset_readiness_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
