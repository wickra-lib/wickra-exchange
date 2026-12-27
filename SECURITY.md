# Security Policy

`wickra-exchange` connects to crypto exchanges and can place authenticated
orders. It handles **secret key material** and **order flow**, so security is a
first-class concern. Please read [THREAT_MODEL.md](THREAT_MODEL.md) for the asset
inventory, trust boundaries and key-handling guarantees.

## Supported versions

This project is pre-1.0. Security fixes land on `main` and ship in the next
release of the `0.2.x` line; `0.2.3` is the latest release and the only one
supported. Please upgrade to it before reporting an issue.

| Version | Supported |
|---------|-----------|
| `main`  | ✅ |
| 0.2.3 (latest) | ✅ |
| < 0.2.3 | ❌ |

## Reporting a vulnerability

**Please do not open a public issue, pull request or discussion for security
problems.** Report privately through either channel:

- GitHub → the repository's **Security** tab → **Report a vulnerability**
  (private advisory), or
- email **support@wickra.org**.

Include a description, affected version/commit, reproduction steps and impact.
**Never include real API keys, secrets or signed request payloads** — redact them.

We acknowledge a report within 5 working days, agree a disclosure timeline, and credit
reporters who wish to be named once a fix ships.

## Before you hand it your keys

This library signs orders with your API secret. Check first that the file you install
was built by this repository. Crates, wheels, sdist, NuGet package, jar and C ABI
archives are attested:

```bash
gh attestation verify <file> --repo wickra-lib/wickra-exchange
```

`npm audit signatures` does the same for the npm package. Both, the signed tag and the
way dependencies are chosen and audited are explained on
[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain).

## Scope

In scope: signing correctness, leakage of secret material (logs, errors, memory),
order-rounding/validation flaws that could mis-size or mis-route an order, and
reconnect/reconciliation gaps that could lose track of open orders. Out of scope:
vulnerabilities in third-party exchanges themselves, and any use that puts secret
keys in a browser or other untrusted client (explicitly unsupported — see the
threat model).
