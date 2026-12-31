# AttackScout

**See your website, your domain and your Linux server the way an attacker does, and know what to fix first.** Any website, whatever it runs on.

## The free agent, for your server

[attackscout-agent](https://github.com/AttackScout/attackscout-agent) checks a server from the inside: known CVEs in system packages and lockfiles, end-of-life software, exposed `.git`, `.env` and backups, file permissions, web server settings, certificates. Open source (MIT), read only, nothing sent by default. Linux, macOS and Windows.

```sh
curl -fsSL https://raw.githubusercontent.com/AttackScout/attackscout-agent/main/install.sh | sh
attackscout-agent db update
attackscout-agent scan --explain
```

"Is this server hit by today's CVE?" takes one command: `attackscout-agent affected CVE-2026-136270`.

In CI: [attackscout-agent-action](https://github.com/AttackScout/attackscout-agent-action). With Docker: [`attackscout/agent`](https://hub.docker.com/r/attackscout/agent).

## Open data, measured every day

- [docker-images-cve-status](https://github.com/AttackScout/docker-images-cve-status): which of the 50 most pulled Docker Official Images are still affected by a given CVE.
- [website-security-index](https://github.com/AttackScout/website-security-index): how many of the 1,000 most popular domains use DMARC, HSTS, CSP, TLS 1.3 and security.txt.

## The free check, from the outside

[attackscout.com](https://attackscout.com/en?utm_source=github&utm_medium=org_profile&utm_campaign=org) gives a site a grade from A to F and a fix for each finding: certificate, email protection (SPF, DKIM, DMARC), security headers, exposed files, domain expiry. No account needed.

## Also here

[Command line](https://github.com/AttackScout/attackscout-cli) · [GitHub Action](https://github.com/AttackScout/attackscout-check) · [MCP server](https://github.com/AttackScout/attackscout-mcp) · [WordPress plugin](https://github.com/AttackScout/attackscout-wordpress) · [Browser extension](https://github.com/AttackScout/attackscout-browser-extension) · [Website security checklist](https://github.com/AttackScout/awesome-website-security-checklist)

Security alerts: [Telegram](https://t.me/AttackScoutAlerts) · [Bluesky](https://bsky.app/profile/attackscout.bsky.social) · Found a flaw in one of our tools? See the [security policy](https://github.com/AttackScout/attackscout-agent/blob/main/SECURITY.md).

Built in the EU.
