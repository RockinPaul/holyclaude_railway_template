# Changelog

## 2026-12-02 — HolyClaude 1.7.1

- `holyclaude` runs `coderluii/holyclaude:1.7.1` (was 1.6.8), which takes in upstream 1.6.9 and
  1.7.0: Node 26.14, Python 3.15, Claude Code, Codex, Gemini CLI and Chromium updates, FFmpeg 9.1 as
  the Full-image default, and Pi Coding Agent 1.7.0 (Azure profiles use the new `azure` provider ID;
  see upstream's `docs/pi-profile-migration.md`).
- **CloudCLI 1.37.11 behind a HolyClaude gateway.** `cloudcli` now starts the official CloudCLI on a
  loopback-only port (3002) and a HolyClaude gateway on `PORT`. The gateway owns sign-in: opaque
  session tokens stored hashed in the account database (seven days), a session list with
  revocation, and password change while signed in (current password required; every session is
  signed out). Upstream's s6 service script and entrypoint are unchanged, so this template's copy
  of the script and its account-claiming entrypoint carry over as they are.
- `API_KEY` is now checked by the gateway rather than by CloudCLI; the advice stays the same — do
  not set it, or the browser is locked out.

### Upgrading an existing deployment

Nothing to change. The account, provider keys and workspace on the volume are kept, and the
entrypoint leaves an existing account alone. **You will be signed out once**: sessions from 1.6.8
are not valid at the new gateway, so sign in again as `admin` with `CLOUDCLI_PASSWORD`. Running
terminals and agent runs end, as on any redeploy.
