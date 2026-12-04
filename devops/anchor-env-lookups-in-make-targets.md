# Anchor Environment-Variable Lookups in Make Targets

Searching an `.env` file for `POSTGRES_DB` matches the name anywhere, including in another variable’s value. A Make target expecting one assignment can wind up with a decoy or multiple lines. Match the start of the line and the `=` as well.

Given a simple `.env` file:

```dotenv
DATABASE_URL=postgresql://localhost/POSTGRES_DB=decoy
POSTGRES_DB=example
```

Use this in the Makefile:

```makefile
.PHONY: print-db
print-db:
	@line=$$(grep '^POSTGRES_DB=' .env) || exit 1; \
	printf '%s\n' "$${line#*=}"
```

`make print-db` prints `example`. The doubled dollar signs let the shell, not Make, perform command substitution and strip everything through the first `=`. The target fails if the assignment is missing.

This assumes a trusted file with one literal `KEY=value` line per key. If your file uses quoting, interpolation, `export`, whitespace around `=`, or duplicate keys with precedence rules, use your application’s dotenv parser instead.
