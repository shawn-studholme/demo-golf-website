# Security Decisions

## 1. Purpose and scope

This is a living log of security controls, decisions, and accepted risks for a demo golf website that uses fictional data only. It covers the GitHub repository, the cloud environment where an AI coding assistant (Claude Code) does the build work, and third-party tools used in the build. The site is not yet built or deployed. The repository owner approves all risk acceptance.

**Verification:** "Verified" means the setting or behavior was checked directly on the date shown. "Owner-attested" means the owner reports it and it was not independently checked.

**Maintenance:** Entries are never deleted. Outdated entries are marked "Superseded" or "Closed".

## 2. Controls in place

| ID | Control | Risk addressed | Where configured | Evidence |
|---|---|---|---|---|
| C-01 | Pull request required to change `main` | Unrecorded direct changes | GitHub ruleset "branch protection baseline" | Verified 2026-12-24: ruleset active, no bypass actors. Required approvals: 0 (see R-02) |
| C-02 | Force pushes to `main` and deletion of `main` blocked | Loss or rewriting of history | Same ruleset as C-01 | Verified 2026-12-24: both rules active |
| C-03 | Limited outbound network access | Data leaving the environment; downloads from unapproved sources | Claude cloud environment settings | Verified 2026-12-24: access is Limited, with one added domain (`cdn.playwright.dev`). The platform's standard developer hosts, such as GitHub and package registries, are also reachable. A request to an unlisted domain was refused |
| C-04 | No project secrets or deployment credentials in the build environment | Credential theft; unauthorized deployment | Claude cloud environment settings | Verified 2026-12-24: no saved secrets or custom variables, and no deployment credentials found. The platform provides its own session tokens and brokered GitHub access to this repository |
| C-05 | Account connectors turned off for build sessions | Exposure of unrelated personal or business data | Claude session settings | Verified 2026-12-24 for one session only: no account connectors loaded. This check does not carry over and must be repeated in each new session. Claude's built-in tools remain available |
| C-06 | Repository deny rules for the AI assistant: force push, push to `main`, merge, deploy, and reading `.env` files | Unauthorized or accidental high-impact actions | `.claude/settings.json` | Verified 2026-12-24: at least one attempt in each category was blocked. Not every rule was tested (see R-01) |
| C-07 | Dependabot alerts | Known vulnerabilities in dependencies | GitHub repository security settings | Verified 2026-12-24: alerts feed accessible, 0 open alerts. The project has no dependencies yet |
| C-08 | Secret scanning | Secrets exposed in the repository | GitHub repository security settings | Verified 2026-12-24: status enabled. Alert contents were not accessible to the assistant |
| C-09 | Secret scanning push protection | Secrets reaching the public repository | GitHub repository security settings | Verified 2026-12-24: push protection is on, but its blocking has not been tested |
| C-10 | Required status check `required-files` must pass before merge to `main` | Missing governance files (SECURITY.md, CODEOWNERS, PR template, Dependabot config) | Workflow `baseline-check.yml` + ruleset "branch protection baseline" | Verified 2026-12-29: PR #3 deleted SECURITY.md, the check failed, merge was blocked, PR closed unmerged |

## 3. Decisions and accepted risks

Status values: **Proposed** (awaiting owner approval), **Accepted**, **Superseded**, **Closed**. Residual risk ratings are qualitative judgments, approved by the risk owner on acceptance.

| ID | Date | Decision or gap | Risk | Compensating control | Residual risk | Risk owner | Status | Review trigger |
|---|---|---|---|---|---|---|---|---|
| R-01 | 2026-12-24 | Deny rules match command text, so coverage is not complete | A prohibited action could be missed by the rules | C-01, C-02, C-04; standing rules in `CLAUDE.md` | Medium | Repository owner | Accepted 2026-12-24 | A rule fails to block an action; deploy credentials are added; rules change |
| R-02 | 2026-12-24 | `main` requires a pull request but 0 approvals | A change could be merged without review | C-01; C-06 blocks merging by the assistant; the owner reviews and merges | Medium | Repository owner | Accepted 2026-12-24 | A second contributor joins; before first deployment |
| R-03 | 2026-12-24 | Repository is public | Anything pushed to any branch is visible and may be copied permanently | Fictional-data-only rule; C-08, C-09. Automated scanning does not reliably detect personal data | Medium | Repository owner | Accepted 2026-12-24 | Real data is considered; any exposure occurs |
| R-04 | 2026-12-24 | Deny rules are broad and also block some harmless actions, including reading `.env.example` | Minor delays; pressure to loosen the rules | Rule changes go through a pull request and are logged here | Low | Repository owner | Accepted 2026-12-24 | A needed task is repeatedly blocked |
| R-05 | 2026-12-24 | AI assistant runs in auto mode, where an automated check replaces most human approval prompts | An unwanted action could proceed without human review | C-01 to C-06; owner review of pull requests | Medium | Repository owner | Accepted 2026-12-24 | An unwanted action occurs; access or credentials are expanded |
| R-06 | 2026-12-24 | Two third-party plugins in use: Impeccable (4.13.20) and mattpocock-skills (1.3.2) | Plugin content can influence the assistant. Impeccable also runs code automatically during sessions. Versions are not pinned by this repository, and the plugins have not had a full code review | C-03 to C-06; owner review of pull requests; actions R-06.1 to R-06.3 | Medium | Repository owner | Accepted 2026-12-24 | Completion of each action R-06.1 to R-06.3; plugin version or publisher changes; unexpected behavior; a plugin is added |
| R-07 | 2026-12-24 | WebKit and its Ubuntu system packages installed in the build environment for Safari-engine testing | Larger software supply chain. Files were not independently integrity-checked, and system package versions are not pinned | Official Playwright and Ubuntu sources; Playwright pinned to 1.63.0; C-03, C-04; not part of the website | Low | Repository owner | Accepted 2026-12-24 | Playwright version changes; a WebKit or Playwright security advisory is issued |
| R-08 | 2026-12-24 | **Environment change:** setup script added to install Chromium and WebKit in new sessions. Approved by the owner | The script runs with administrator rights at session setup. A failed install gives a warning and does not stop the session, so browser tests could be unavailable | Script contains no secrets; C-03, C-04; environment changes require the owner to see final settings first. Not yet proven in a new session | Low | Repository owner | Accepted 2026-12-24 | First new session; script or Playwright version changes; an install fails |
| R-09 | 2026-12-24 | **Owner decision:** a secondary Microsoft download domain used by Playwright stays blocked | Browser installation could fail if the primary domain stops serving these files | Primary domain (`cdn.playwright.dev`) is allowed and worked when tested | Low | Repository owner | Accepted 2026-12-24 | Browser installation fails |
| R-10 | 2026-12-29 | Actions pinned to full commit SHAs | Dependabot does not raise vulnerability alerts for SHA-pinned actions | Dependabot version updates (weekly) propose new pinned versions as PRs, reviewed through the gate | Low | Repository owner | Accepted 2026-12-29 | An action advisory is published; schedule changes |

### Actions for R-06

| ID | Action | When | Status | Evidence |
|---|---|---|---|---|
| R-06.1 | Set `"telemetry": false` in `.impeccable/config.json` and confirm Impeccable honors it | Before the build | Done 2026-12-24 | Verified against a local test server (plugin 4.13.20, engine 0.1.55). With telemetry off, the design-choice report was not sent; with it on, it was sent. **Limitation:** the setting does not stop a separate request for design ideas, which carries a random key, the request type, and a counter. No project content was seen in it. That service is not on this environment's allowed-domain list |
| R-06.2 | Remove mattpocock-skills, then review R-06 | After the initial review period | Open | None yet |
| R-06.3 | Remove Impeccable, then review R-06 | After the build | Open | None yet |

## 4. Planned controls

These are not in place.

- CodeQL code scanning (verified as not configured on 2026-12-24)
- Merge blocking on serious security findings
- GitHub Actions controls from the owner's GH-200 plan (specific controls to be added)
