# Using bopip-view-deps

This usage guide shows how to run bopip-view-deps on SQL statements, from a one-off view deps check to a step in a CI job.

```sh
python -m bopip-view-deps input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N statements |
