# Security Policy

`claude-red` is an offensive security tooling library. Its content describes attack methodologies for use by red team operators, penetration testers, and security researchers.

## Intended Use

These skills are intended for:

- Penetration testing engagements with documented scope and rules of engagement
- Bug bounty programs with explicit written permission for the techniques described
- CTF competitions and security training environments
- Independent vulnerability research with responsible disclosure


This repository is signed by arinze1. Verify commit signatures with:

```bash
git log --show-signature
```

If you receive a `claude-red` archive from a third party (mirror, pastebin, package manager), verify it against the upstream repository before using.

## Scope

| In scope | Out of scope |
|---|---|
| Issues in repository content (skills, scripts, install logic) | Vulnerabilities in third-party tools mentioned in skills |
| Malicious payloads in examples | The Claude platform itself (report to Anthropic) |
| Unsafe installation defaults | Bugs in tools you find using this library |
| Leaked credentials in example traffic | Bugs in your own implementation of techniques described |

## Acknowledgements

We credit researchers who report security issues responsibly in the project [CHANGELOG](CHANGELOG.md). Let us know if you'd prefer to remain anonymous.
