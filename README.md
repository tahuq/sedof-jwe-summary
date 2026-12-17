# sedof-jwe-summary

A tiny Python checker: jwe summary for JSON Web Tokens, readable in one sitting.

Jwe summary checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about jwe summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/sedof-jwe-summary/releases) and [wiki](https://github.com/tahuq/sedof-jwe-summary/wiki)

## Quick start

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

## The problem

What goes wrong in practice: HS256 and RS256 confusion lets a public key be used as an HMAC secret; and separately, clock skew between issuer and verifier needs a small leeway.

## Setup

```sh
pip install git+https://github.com/tahuq/sedof-jwe-summary
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Alg none must be rejected, or anyone can forge a token.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token.

## Example run

```
[OK] sedof-jwe-summary token=1 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] sedof-jwe-summary token=2 clock skew between issuer and verifier needs a small leeway
[FIXABLE] sedof-jwe-summary token=3 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] sedof-jwe-summary token=4 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] sedof-jwe-summary token=5 the payload is only encoded, not encrypted, unless it is a J
[WARN] sedof-jwe-summary token=6 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
