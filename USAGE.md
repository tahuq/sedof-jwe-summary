# Using sedof-jwe-summary

This usage guide shows how to run sedof-jwe-summary on JSON Web Tokens, from a one-off jwe summary check to a step in a CI job.

```sh
python -m sedof-jwe-summary sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |
