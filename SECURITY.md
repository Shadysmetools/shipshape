# Security policy

ShipShape drives real browsers and desktops, reads your code and can send results to chat channels, so security reports matter.

## Supported versions

Only the latest release on the default branch gets fixes.

## Report a vulnerability

**Do not open a public issue for a security problem.** Use GitHub's private reporting instead:
[Report a vulnerability](https://github.com/Shadysmetools/shipshape/security/advisories/new) (Security tab, "Report a vulnerability").

Please include:
- what an attacker can do, and under which configuration (`qa.config.yaml` settings, channel, OS);
- the smallest steps to reproduce, with fake data only;
- the ShipShape version or commit.

Never paste real API keys, tokens, customer data or screenshots of real screens. Run `python scripts/privacy.py scan <file>` on anything you attach.

You can expect an acknowledgement within 7 days. Fixes are released with a CHANGELOG entry, and reporters are credited unless they ask not to be.

## In scope

- Bypasses of the safety gates: host allow-list, `live: true` stop-before-input, payment refusal, desktop allow-list, owner-approval hooks.
- Leaks through the privacy filter or the delivery channels (secrets, emails, user paths).
- Key-store issues in `scripts/keys.py`.
- Command injection through plans, configs or ticket text.

## Out of scope

- Findings in third-party services (Telegram, WhatsApp, Slack, Odoo) themselves.
- Issues that need an attacker to already control your machine or your `qa.config.yaml`.
