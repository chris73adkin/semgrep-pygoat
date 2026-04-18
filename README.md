# semgrep-pygoat

GitHub Actions pipeline that scans [OWASP pygoat](https://github.com/adeyosemanputra/pygoat) (a deliberately vulnerable Django app) with Semgrep.

## What it does

On every push to `main`, every PR, every Monday at 04:17 UTC, and on manual dispatch:

1. Clones the latest pygoat source into `target/`.
2. Runs Semgrep with four rule packs: `p/python`, `p/django`, `p/security-audit`, `p/owasp-top-ten`.
3. Uploads SARIF to GitHub Code Scanning (findings appear in the Security tab).
4. Uploads the SARIF file as a 30-day artifact for offline inspection.

The job uses the `semgrep/semgrep:latest` container, so no local Semgrep install is needed.

## Changing the target

Edit `target` clone URL in `.github/workflows/semgrep.yml` to point at any other goat app (NodeGoat, railsgoat, WebGoat, etc.) — adjust the `--config` flags to match the language.

## Running locally

```bash
docker run --rm -v "$PWD:/src" semgrep/semgrep:latest \
  semgrep scan --config p/python --config p/django \
    --config p/security-audit --config p/owasp-top-ten \
    --metrics=off /src
```

## Code Scanning prerequisites

SARIF upload requires `security-events: write` (already set in the workflow) and either a public repo or GitHub Advanced Security enabled.
