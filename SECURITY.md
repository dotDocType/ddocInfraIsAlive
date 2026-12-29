# Security

## Report a vulnerability

Use GitHub's private reporting: [open a private report](https://github.com/dotDocType/ddocInfraIsAlive/security/advisories/new). Do not open a public issue for it.

Say which version or commit you used, what an attacker needs, and how to reproduce the problem. Only the latest commit of the default branch gets fixes.

## What to know before you use it

- The endpoint is reachable from the internet. Every call needs a Microsoft Entra ID token from a caller on the allowlist.
- Any allowed caller can query and start every registered resource. There are no permissions per caller, and starting resources costs money.
- The function's identity can only read and start the registered resources, through a custom role. Keep write and delete actions out of the `RequiredActions` of your own profiles.
- `config/ddocinfraisalive.json` holds your resource IDs and caller object IDs. It is git-ignored; keep it out of public repositories.
