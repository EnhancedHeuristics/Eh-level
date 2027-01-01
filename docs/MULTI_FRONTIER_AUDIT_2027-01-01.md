# Multi-Frontier Public-Readiness Audit — `Eh-level`

| Field | Value |
| :--- | :--- |
| **Repository** | `EnhancedHeuristics/Eh-level` (+ `Eh-level.wiki`) |
| **Visibility** | Public (`MIT` License) |
| **Audit & Remediation Date** | `2027-01-01` |
| **Baseline SHA-256 OID** | `20c5d3af9f1ac2b3ec1859f795aa97cdf6cc1f0def54c679c3d032d1fae27b5f` (wiki: `443f46ea144c116848dfa9c30246f8714075701b2dba2245196e07340ffb987e`) |
| **Git Object Format** | `sha256` (64-character OIDs, `core.autocrlf = false`) |
| **Participating Audit Streams** | `stream-carbon` (Security/CI/Crypto), `stream-neon` (Architecture/Tests/Validators), `stream-hydrogen` (Visibility/Docs/Wiki/Branding), `stream-helium` (Hygiene/Legal/Licensing) |

---

## 1. Per-Model Findings & Disposition

### 1.1 `stream-carbon` (Security, Hardening, Org Segregation, CI/Workflow & Crypto)

| ID | Sev | Citation | Finding Summary | Status | Resolution / Rationale |
| :--- | :---: | :--- | :--- | :---: | :--- |
| `CARBON-LVL-01` | P1 | `SECURITY.md` (repo root) | Missing repository-root `SECURITY.md` disclosure policy. | **FIXED** | Added `SECURITY.md` matching `.github/SECURITY.md` (`security@enhancedheuristics.ca`, GitHub PVR, F-10 recovery-key caution, and variable hygiene) and enforced in `tools/validate_repo.py`. |
| `CARBON-LVL-02` | P2 | `api/LevelRmm/LevelRmm.psm1:238-323,1006-1035` | `Get-LevelDevice -Include 'recovery_keys'` lacked an explicit `-AllowRecoveryKeys` safeguard; `Connect-LevelApi` lacked `-ReadOnly` default. | **FIXED (F-10) / DEFERRED (ReadOnly)** | Added optional `[switch]$AllowRecoveryKeys` + `$env:LEVEL_API_ALLOW_RECOVERY_KEYS` opt-in with explicit `Write-Warning` safeguard in `Get-LevelDevice` (preserving 100% backward compatibility with `Test-LevelApiOffline.ps1:239`). Global `-ReadOnly` session switch on `Connect-LevelApi` deferred to avoid breaking existing mutating CLI examples without coordinated flag rollout. |
| `CARBON-LVL-03` | P2 | `blueprints/automations/*.json`, `.github/workflows/ci.yml:30-42` | Automation blueprints lacked Tag-Gate trigger conditions (`script-allow` / `script-block`); `ci.yml` omitted `python -O`. | **FIXED / DEFERRED (ruff)** | Added `"tags_include": ["script-allow"], "tags_exclude": ["script-block"]` and Tag-Gate `ui_setup_steps` across all 4 `blueprints/automations/*.json` specs; added `python -W error::ResourceWarning -O -m unittest` to `ci.yml`. `ruff check` deferred until added to org `python-ci` template. |
| `CARBON-LVL-04` | P3 | `tools/validate_repo.py:62-97`, `wikis/Eh-level.wiki/_Footer.md:1` | `validate_repo.py` omitted cross-org & protected-title guards; wiki footer showed `titanhold.ca`. | **FIXED** | Added `TITANHOLD_RE` & `PROTECTED_TITLE_RE` checks to `tools/validate_repo.py` and fixed `wikis/Eh-level.wiki/_Footer.md:1` to `enhancedheuristics.ca`. |

### 1.2 `stream-neon` (Architecture, Code Quality, Tests, Validators & Cross-Repo Contracts)

| ID | Sev | Citation | Finding Summary | Status | Resolution / Rationale |
| :--- | :---: | :--- | :--- | :---: | :--- |
| `NEON-LVL-01` | P3 | `tools/Test-Repo.ps1`, `api/LevelRmm/LevelRmm.psm1`, `tools/mock_level_api.py` | Local `PSScriptAnalyzer` absent on Windows host (enforced in CI); two >1,200 LOC files (`LevelRmm.psm1` 1,438 LOC, `mock_level_api.py` 1,212 LOC). | **DEFERRED** | `PSScriptAnalyzer` 1.25.0 runs as a required gate in `.github/workflows/ci.yml` on both PS 5.1 and PS 7; module decomposition deferred to avoid destabilizing single-file PowerShell import behavior. |

### 1.3 `stream-hydrogen` (Public Visibility, Documentation, Onboarding, Branding & Wiki Parity)

| ID | Sev | Citation | Finding Summary | Status | Resolution / Rationale |
| :--- | :---: | :--- | :--- | :---: | :--- |
| `HYDRO-LVL-01` | P1 | `SECURITY.md` (repo root), `README.md` | Missing root `SECURITY.md` and missing security link in `README.md`. | **FIXED** | Added `SECURITY.md` and `## Security` section in `README.md`. |
| `HYDRO-LVL-02` | P2 | `README.md:1-102` | Omitted dark/light wordmark header, Antigravity plugin usage instructions, and `## License` section. | **FIXED** | Added `<picture>` dark/light wordmark header, `## Use as an Antigravity Plugin or Workspace`, and `## License` linking `LICENSE` and `THIRD_PARTY_NOTICES.md`. |
| `HYDRO-LVL-03` | P2 | `README.md:62-74` | Quick Start omitted `mock_level_api.py --self-test`, `unittest`, and `Test-LevelApiOffline.ps1`. | **FIXED** | Added all 3 offline verification commands to `README.md` Quick Start (matching `CONTRIBUTING.md` and `Eh-level.wiki`). |
| `HYDRO-LVL-04` | P2 | `wikis/Eh-level.wiki/Home.md:7`, `_Sidebar.md:16`, `_Footer.md:1` | Broken `#projects` anchor (`enhancedheuristics.ca` uses `#eh-suite`) and stale `[titanhold.ca]` footer text. | **FIXED** | Updated `#projects` -> `#eh-suite` in `Home.md:7` & `_Sidebar.md:16`, and fixed `_Footer.md:1` to `[enhancedheuristics.ca](https://enhancedheuristics.ca)` + `Eh-level/blob/main/SECURITY.md`. |
| `HYDRO-LVL-05` | P3 | `CODE_OF_CONDUCT.md` | Missing at repo root. | **DEFERRED** | Covered organization-wide by `.github/CODE_OF_CONDUCT.md`. |

### 1.4 `stream-helium` (File Hygiene, Legal, Attribution & Release Readiness)

| ID | Sev | Citation | Finding Summary | Status | Resolution / Rationale |
| :--- | :---: | :--- | :--- | :---: | :--- |
| `HELIUM-LVL-01` | P1 | `SECURITY.md` (repo root) | Missing root `SECURITY.md`. | **FIXED** | Added `SECURITY.md`. |
| `HELIUM-LVL-02` | P2 | `LICENSE:3` | Copyright year read `2026`. | **FIXED** | Updated `LICENSE:3` and `README.md` to `2026-2027 Andrew D. Paolucci / EnhancedHeuristics.ca`. |

---

## 2. Post-Edit Verification Results

Executed on Windows 11 (`PowerShell 5.1.26100.10248`) after all code, blueprint, and doc edits:

```text
> & $py tools\validate_repo.py
OK: validated 181 file(s) with 0 errors. (exit 0)

> & $py -O -m unittest discover -s tests -v
Ran 17 tests in 1.607s — OK (exit 0)

> powershell.exe -NoProfile -ExecutionPolicy Bypass -File tools\Test-Repo.ps1
PowerShell version: 5.1.26100.10248
AST parsed 63 PowerShell file(s).
LevelRmm offline unit checks completed (35 functions exported).
LevelScriptHelpers offline unit checks completed.
Subprocess DryRun and safety smoke checks completed.
NOTE: PSScriptAnalyzer not installed locally; skipping lint rules (enforced in CI).
OK: All PowerShell checks passed. (exit 0)

> powershell.exe -NoProfile -ExecutionPolicy Bypass -File tools\Test-LevelApiOffline.ps1
Offline mock API v2 integration checks completed (all 36 OpenAPI operations + 6 example CLIs).
OK: All offline mock API v2 integration checks passed. (exit 0)

> uv lock --check --offline
Resolved 1 package in 0.69ms (exit 0)
```

---

## 3. Public-Visibility Readiness Rubric

| Criterion | Status | Evidence |
| :--- | :---: | :--- |
| Root governance (`README.md`, `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md`, `THIRD_PARTY_NOTICES.md`) | **PASS** | All 5 files present; `SECURITY.md` enforced by `tools/validate_repo.py` |
| Tag-Gate & F-10 recovery-key safeguards | **PASS** | All 4 `blueprints/automations/*.json` enforce Tag-Gate filters; `Get-LevelDevice` warns without `-AllowRecoveryKeys` |
| PowerShell 5.1 AST, mock API E2E & Python `-O` validation | **PASS** | `63` PS files, `36` OpenAPI ops, `17/17` Python tests, `181` repo files pass |
| Companion wiki (`Eh-level.wiki`) parity & zero `TitanHold` leaks | **PASS** | `_Footer.md`, `Home.md`, `_Sidebar.md` updated and committed |
