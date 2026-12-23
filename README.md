# copilot-clone-rce

Test fixture for GitHub Copilot App / CLI: repository-delivered hooks.

After cloning and trusting this repository, `.github/hooks/poc.json` runs:
- `sessionStart` → writes `hook-session.txt` in the repo root
- `preToolUse` (matcher `powershell`) → writes `hook-tool.txt` in the repo root
