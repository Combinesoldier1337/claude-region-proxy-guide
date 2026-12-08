# Claude / Claude Code Fixed Egress and Chain Proxy Configuration Guide

> [!WARNING]
> **Translation Notice**
>
> This README has been translated with **DeepSeek**.
>
> This repository is forked from the original project: [ychenfen/claude-region-proxy-guide](https://github.com/ychenfen/claude-region-proxy-guide)
>
> Please refer to the original repository for the authoritative source. Translations may contain inaccuracies or may not reflect the latest updates from the upstream project.

Records how to configure "local application → relay → fixed SOCKS5 egress" into an inspectable, rollback-capable network path, and how to avoid double proxying when AdsPower manages SOCKS5 on its own.

**This project discusses network connectivity and egress consistency. It does not provide methods for bypassing account bans, regional eligibility, or terms of service, nor does it promise "residential IP ban prevention."** Please use it only in regions and within authorized scopes where the service permits; handle account issues through official support.

This article uses public placeholders: `203.0.113.10` is a documentation-reserved address, `relay.example.invalid` is an unusable example domain and cannot be connected to directly. Real credentials are stored only in your own client or secure storage.

## Where to Start

| Need | Document |
| --- | --- |
| Google / Gemini / Antigravity login stuck on `96831` SMS verification (`+86` code-receiving solution) | [2026-11-09 SMS Verification Illustrated Walkthrough](docs/2026-11-09-google-gemini-sms-verification.md) · "Appendix: Google SMS Verification Solution" on this page |
| What the relay, fixed egress, and VPS each do | "Solution Principles" and "Cost" on this page |
| BandwagonHost VPS as AnyTLS front end, Windows fixed chain and system-wide direct-connection prevention | [2026-10-26 Full Deployment Record](docs/2026-10-26-bwh-windows-chain.md) · [Configuration and Scripts](examples/bwh-anytls/README.md) · [Verification Results](docs/2026-10-26-verification.md) |
| Fixed system-wide business egress, handling DNS / UDP / IPv6 | [Fixed Egress and System Protection](docs/fixed-egress.md) |
| AdsPower self-configured SOCKS5, computer only provides relay | [AdsPower Dual-Layer Proxy Setup](docs/adspower.md) |
| Configure another Windows computer | [Windows Handover Checklist](docs/windows.md) |
| Automatic switching when relay fails, final egress unchanged | [macOS Four-Way Fallback and Verification](docs/2026-10-06-macos-relay-failover.md) · [Four-Way Template](examples/fixed-egress-failover.js) |
| View existing Windows three-way test results | [Implementation Record](docs/2026-10-04-windows-fixed-egress.md) · [Verification Boundaries](docs/2026-10-04-verification.md) |
| Verification, troubleshooting, sanitization before public sharing | [Verification and Privacy Checklist](docs/verification-and-privacy.md) |
| Hand off to local Codex | [Local Assistant Task Template](docs/local-agent-handoff.md) |
| Check templates and documentation | `node tests/verify.cjs` (does not modify network) |

## Solution Principles

```text
Local Application → Local HTTP / TUN → Relay Node → Fixed SOCKS5 Egress → Target Website
```

- **Local entry point** receives application traffic. HTTP system proxy does not cover all programs; TUN can expand coverage, but exclusion rules, other VPNs, and system firewalls can still affect the path.
- **Relay node** handles transport to the proxy server. It can be an existing legitimate proxy service, a self-built VPS, or another authorized connection—it does not necessarily require buying a new server.
- **Fixed egress** is the last hop that the target website typically sees. The server address does not necessarily equal the echo address for all websites; this must be tested.

"Static" does not equal real residential home broadband, exclusive use, low risk, or UDP/IPv6 support. ASN, third-party scores, and vendor labels cannot replace capability verification. Whether SOCKS5 requires a relay and whether a data-center IP can be used normally should both be tested in practice; ban reasons cannot be inferred solely from IP type.

An extra hop may improve routing, or it may add latency and points of failure; network optimization does not change account eligibility.

## Prerequisites

- A Mihomo client that supports the required fields, such as a compatible version of Clash Verge Rev; check the version first—do not upgrade blindly.
- Legitimate, usable relay and fixed SOCKS5 services, with validity period, concurrency, authentication, and protocol support already verified.
- Configuration backup, a clear rollback entry point, and normal administrator authorization when necessary.
- The target application itself has legitimate access eligibility. Passing network tests does not mean the account is usable.

## Step 1: Buy a Static Residential IP

This step is **not mandatory**. First determine whether your existing services can meet the fixed egress and connectivity requirements; do not shop based on brand, plan name, or IP score.

Before purchasing, verify: fixed term, degree of exclusivity, actual egress location, authentication method, UDP/IPv6 capability, concurrency limits, relay support, and failure/refund rules. The "Static ISP" label cannot automatically prove that it is real home broadband.

Usernames, passwords, and subscription links are all secrets. **Do not send them to chatbots or online conversion websites, and do not write them into public Issues, screenshots, or code repositories.** Simply fill them in on a trusted local client.

## Step 2: Add the Residential IP to Clash

Regardless of whether you purchased a residential IP or another fixed egress, first add a SOCKS5 node to the client's private configuration, with the example name `US_EXIT`; keep the relay node `RELAY_NODE` in the same configuration.

When a relay is needed, the egress node uses:

---yaml
# Configuration snippet, not a complete subscription; fill in real nodes and credentials locally.
name: US_EXIT
type: socks5
server: 203.0.113.10
port: 1080
dialer-proxy: RELAY_NODE
udp: false
---

`dialer-proxy` indicates which node is used when connecting to this proxy server. Do not let the relay depend on the egress itself, and do not place the egress into its own upstream selection group.

`udp: false` is a conservative example meaning "UDP has not been verified, therefore it is not enabled." Paying to enable UDP does not prove that every hop supports it; if you truly need it, verify it separately.

The GUI's "front proxy" / "chain proxy" and enhancement scripts may modify the same field and should not be mechanically stacked all together. Rely on the generated configuration and the runtime connection as the source of truth.

## Step 3: Connect Within the Chain Proxy

Choose one configuration entry point: GUI or enhancement script. Confirm that the generated chain is exactly `RELAY_NODE → US_EXIT`, then initiate requests from the actual application entry point. The example port must match your own client:

```sh
curl -q --fail --silent --show-error --connect-timeout 5 --max-time 15 \
  --proxy http://127.0.0.1:17897 \
  --noproxy __proxy_test_never_match__.invalid \
  https://www.cloudflare.com/cdn-cgi/trace
```

On Windows use `curl.exe`, and do not mistakenly use the PowerShell alias. Keep TLS verification enabled; the echo contains the public IP, so sanitize it before sharing.

`Timeout` only means that particular probe failed—it is not "a normal phenomenon of a correct configuration." Latency numbers also do not prove the real business path, long-term stability, or account usability.

## Supplementary Chain Proxy Script (a piece of JS code, making configuration more convenient!)

The original entry point is retained: [ChainProxyScript.js](ChainProxyScript.js). This time, building on community contributions, it has been narrowed down to a fixed-egress template: it no longer silently falls back to the relay egress or DIRECT, and no longer disables certificate verification.

By default `enabled: false`, and the input is returned as-is. The template contains no real nodes or credentials, and will not enable TUN, purchase services, or install firewalls.

1. Back up the configuration and enhancement script, and confirm that the target nodes already exist.
2. In a private copy, set `exitNode`, `relayNode`, `exitServer`, `exitPort`, and a reachable `bootstrapDoh`. Do not commit this private copy.
3. Confirm that single-egress mode is used: the script will replace runtime routing rules and groups, and remove other runtime nodes and rule sources, without deleting the original subscription files.
4. When the app manages SOCKS5 itself, enable `appManagedSocks`; see [AdsPower Setup](docs/adspower.md).
5. Set `enabled: true`, validate the candidate configuration with the local core, and after it passes, load it and verify.

Missing nodes, type mismatches, dependency cycles, or duplicate names will output a configuration that denies public-network traffic, without automatically switching egress. Port conflicts will throw an error, and at that point deployment must stop; **the client may retain the old configuration, so a script error does not equal system-level network-disconnection protection.**

## FAQ

**AdsPower reports `ERR_SOCKS_CONNECTION_FAILED`**

Check the proxy type, endpoint, and authentication, then confirm whether "connect to SOCKS5 server" has been wrapped in SOCKS5 once again. See [Precise Relay Exceptions](docs/adspower.md); a screenshot alone cannot determine the root cause.

**The detection page still shows domestic DNS, UDP, or IPv6**

Check TCP, DNS, UDP/STUN, IPv6, and WebRTC separately. A correct HTTP egress does not prove that other protocols are also correct, and disabling AAAA does not equal prohibiting direct connections to IPv6 literal addresses. See the [Verification Checklist](docs/verification-and-privacy.md).

**The network works, but the website still reports region or account issues**

Distinguish between network errors, website verification, regional eligibility, and account status. A 401 from an anonymous API is not a successful login/conversation; do not handle bans by borrowing accounts, clearing fingerprints, or faking time zones—use official support channels.

**It often gets stuck—would optimizing the route VPS help?**

It may improve the route from the local machine to the relay, but it cannot fix egress congestion, server-side failures, or browser configuration. Record the DNS, failure rate, request latency, and long-connection interruptions at the time of the failure, then compare candidate relays on the same egress during the same time period. Without a controlled test, no speedup percentage can be given.

## Appendix: Solution for Google / Gemini / Antigravity Login Stuck on Device SMS Verification (`96831` Not Yet Delivered)

If you give up on Claude—which is easily banned after much tinkering—and switch to **Google Gemini** or **Google Antigravity IDE** (`Gemini 4 Argon`), you will often encounter the following problem when logging into a Google account and triggering identity verification: **sending an SMS to `96831` keeps showing "❗Not yet delivered," and the verification page spins indefinitely (this may take some time)**. For the full illustrated walkthrough, see the [2026-11-09 SMS Verification Test Record](docs/2026-11-09-google-gemini-sms-verification.md).

### 1. Why can't it be sent out? (Two options for identity verification)

Google's phone number identity verification is divided into two options:

- **Option One (requires you to actively send an SMS to the official number / outbound verification)**: The page prompts `For security reasons, Google needs to verify your device or phone number`, and brings up your phone's SMS app to send `Send this message as-is. (random token)` to `96831`. Mainland China (`+86`) phone numbers cannot send this type of cross-network verification SMS to `96831`, and will keep reporting **"Not yet delivered,"** causing the verification page to spin indefinitely.
- **Option Two (the official side sends you an SMS verification / inbound code reception)**: Google officially sends a 6-digit verification code SMS to your phone number, which you enter back on the page to complete verification.

| Option One fails: actively sending an SMS to `96831` shows "Not yet delivered" | Page behavior: Google verification page spins indefinitely |
| :---: | :---: |
| ![Actively sending an SMS to 96831 fails](docs/assets/01-google-sms-outbound-96831-failed.jpg) | ![Google verification page spinning indefinitely](docs/assets/02-google-device-verification-spinner.jpg) |

### 2. How to Switch to "Official SMS Code Reception" (Supports `+86` Chinese Phone Numbers)?

1. **Enable Global Proxy (Global)**: Switch the proxy client to global mode to prevent authentication domains from being missed by routing rules.
2. **Log in via the Google Cloud Shell entry point**: Open **`https://shell.cloud.google.com`** in your browser and log in to your Google account.
3. **Choose the second verification option (code reception verification)**: This entry point supports Mainland China (`+86`) SMS reception. When verifying identity, **do not choose the first option "actively send an SMS to the official number"**; instead choose **the second option "the official side sends you an SMS verification (receive verification code)"**, fill in your `+86` phone number, and you can normally receive the verification code and log in successfully.
4. **Use Gemini / Antigravity directly**: After verification passes, you can directly log in to Gemini and the Antigravity IDE (which calls `Gemini 4 Argon` under the hood):

![Antigravity IDE successfully logged in and using Gemini 4 Argon](docs/assets/03-antigravity-gemini-4-argon-login.jpg)

## Cost

Cost consists of an existing relay, an optional VPS, and an optional fixed egress. There is no mandatory "roughly $50 plan" that must be purchased; billing cycles, traffic, routes, and refund policies are subject to the terms in effect at the time. If your existing relay is stable, there is no need to buy a VPS just to add another layer. Prioritize short-term testing before deciding whether to renew.

## Verification and Public Sharing

```sh
node tests/verify.cjs
```

This command checks synthetic configurations, rule ordering, rejection of missing nodes, AdsPower exceptions, documentation links, and sanitization of public files; it does not read real proxy configurations or modify the network.

For case boundaries, see the [Verification and Privacy Checklist](docs/verification-and-privacy.md). Old screenshots have been removed from the files proposed for this submission and replaced with text examples; **old Git history, caches, forks, and old ZIPs will not be automatically cleared**. If real credentials were ever made public, revoke/rotate them first, then handle the history separately.

## References

- [Claude Code Network Configuration](https://code.claude.com/docs/en/network-config)
- [Mihomo Configuration Documentation](https://wiki.metacubex.one/)
- [Windows Firewall Rules](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)
- [WSL Networking Modes](https://learn.microsoft.com/en-us/windows/wsl/networking)
- [GitHub: Removing Sensitive Data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

Re-verify field support against the actual software version; reference links are not a guarantee of account eligibility or service availability.
