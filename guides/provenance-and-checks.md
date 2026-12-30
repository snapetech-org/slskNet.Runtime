[slskNet.Runtime](../README.md) / [Guides](README.md) / Provenance and checks

# Provenance and checks

- [References](#references)
- [Local security scanning](#local-security-scanning)

## References

- [Fork runtime changes](../docs/fork-runtime-changes.md)
- [Nicotine+ protocol documentation](https://nicotine-plus.org/doc/SLSKPROTOCOL.html)
- [SoulseekProtocol - Museek+](https://www.museek-plus.org/wiki/SoulseekProtocol)
- Original project: Soulseek.NET by JP Dillingham

## Local security scanning

Run `./scripts/security-scan-local.sh` for local Semgrep CE and the Trivy scanners that fit this repository. The installed pre-commit hook runs Semgrep on staged source/config files only; Trivy runs on demand or in CI. This public repository also runs Semgrep CE in GitHub Actions on changes and weekly. See [security-scanning.md](../docs/security-scanning.md). Use `./scripts/update-security-tools.sh` to refresh local scanner data and the Trivy database.

[All guides](README.md) · [Back to slskNet.Runtime](../README.md)
