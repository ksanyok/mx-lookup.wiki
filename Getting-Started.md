# Getting started

## Requirements

Node.js 18 or newer. No other dependencies.

## Install

```bash
# one-off run
npx github:ksanyok/mx-lookup example.com

# global CLI
npm install -g github:ksanyok/mx-lookup

# as a library in your project
npm install github:ksanyok/mx-lookup
```

## First run

```bash
mx-lookup example.com
```

Each MX is shown as its priority and host name, with the resolved addresses (and PTR names with `--ptr`) underneath. The detected provider is printed at the top. Problems follow: `✖` errors mean some mail will bounce, `!` warnings point to fragile setups, `i` notes are informational.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | No errors (warnings allowed unless `--strict`) |
| 1 | Errors found (or warnings with `--strict`) |
| 2 | Bad arguments or the check could not run |

## More examples

**Accepts an email address too**

```bash
mx-lookup support@example.com
```

**Include reverse DNS of each server**

```bash
mx-lookup example.com --ptr
```

**JSON for scripts**

```bash
mx-lookup example.com --json | jq -r '.records[] | "\(.priority) \(.exchange) \(.provider)"'
```

## Without installing anything

Use the [online MX Lookup](https://promopilot.link/en/tools/mx-lookup.php?utm_source=github&utm_medium=repo&utm_campaign=tools&utm_content=mx-lookup).
