# Security Policy

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues, discussions, or pull requests.

1. **Primary Channel — GitHub Private Vulnerability Reporting:**
   Open the **Security** tab on `EnhancedHeuristics/Eh-level` and select **Report a vulnerability** to submit a private advisory directly to maintainers.
2. **Secondary Channel — Email:**
   If Private Vulnerability Reporting is unavailable, email **security@enhancedheuristics.ca** with:
   - Affected script, module function, blueprint, or commit SHA (64-character SHA-256)
   - Clear description of the issue and potential impact
   - Minimal synthetic reproduction (`tools/mock_level_api.py` / `-DryRun`) — never include live `LEVEL_API_KEY`, `LEVEL_WEBHOOK_SECRET`, enrollment URLs, recovery keys, or tenant hostnames
3. **Direct Messaging:**
   Message **+1 (437) 332-1211** via **Signal** or **Telegram**.

## Security Boundaries & Response Expectations

- **Least privilege & F-10 recovery-key caution:** Prefer Read-Only Level.io API keys for reporting; treat `-Include 'recovery_keys'` as sensitive secret retrieval (`-AllowRecoveryKeys` recommended).
- **Pre-execution variable safety:** Never interpolate untrusted `{{VariableName}}` values directly into PowerShell `LOCAL SYSTEM` scripts without strict allowlisting (see `knowledge/scripting-and-variables.md`).
- **Acknowledgement target:** Within **72 hours**.
- **Provenance:** This repository uses 64-character SHA-256 Git object IDs (`Git 2.41+`).
