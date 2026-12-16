<div align="center">

# Claude-Guardian

**Your Agent, armed with real-world experience, helps you prepare, check and stabilize your Claude environment.**

Pre-subscription prep · Account pacing · Fixed egress IP · Local / VM / VPS · Firewall & route tuning · Tiered authorization

<p>
  <a href="https://trendshift.io/repositories/315286?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-315286" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/315286/daily?language=Python" alt="DUNHKpcc%2FClaude-Guardian | Trendshift" width="250" height="55"/></a>
  <a href="https://trendshift.io/repositories/315286?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-315286" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/315286/daily" alt="DUNHKpcc%2FClaude-Guardian | Trendshift" width="250" height="55"/></a>
</p>

[中文](README.md) · **English** · [日本語](README.ja.md)

[Capabilities](#capabilities) · [Ground rules](#ground-rules) · [Tiered authorization](#tiered-authorization) · [Quick start](#quick-start) · [Routes](#routes) · [Docs](#documentation)

[GPL-3.0-only](LICENSE) · [Changelog](CHANGELOG.md) · [Decision log](docs/decisions.md) · [Report an issue](https://github.com/DUNHKpcc/Claude-Guardian/issues)

</div>

---

Claude-Guardian is a Skill for Agents: it equips your Agent with real-world experience, curated references, and scripts to prepare your Claude subscription, account, fixed egress, and runtime environment for your specific setup—while keeping high-risk decisions with you.

> The Chinese [README.md](README.md) is the source text; where they differ, the Chinese version wins. The source library under `skills/` is in Chinese.

## Partners

<div align="center">
  <p>
    <a href="https://www.adspower.net/share/PcqC78"><img src="docs/partners/adspower.jpg" alt="AdsPower Antidetect Browser · Isolated browser profiles" width="780" /></a><br />
    AdsPower Antidetect Browser · "one window, one account, one IP" isolated profiles to reduce ban risk. Sign up via the link before 2027-04-30 for a free <b>10-profile 7-day trial</b> (activate under "Free Trial" at the bottom-left of the client). Code <code>PcqC78</code>: 10% off first 30-day plan, extra 5% off other plans (up to 50% off 360-day plans in Dec). Click to open.
  </p>
  <p>
    <a href="https://proxylane.dev/go/cg"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/partners/proxylane-en-dark.png"><img src="docs/partners/proxylane-en-light.png" alt="ProxyLane · static residential IP for Claude" width="780" /></picture></a><br />
    ProxyLane · dedicated static residential IP for Claude: native ISP, strict IP and subnet screening. Code <code>GUARDIAN30</code> takes 30% off static IPs. Click the image to open.
  </p>
  <p>
    <a href="https://api.dpccgaming.xyz"><img src="docs/partners/dpcc-api.webp" alt="DPCC API" width="380" /></a>&nbsp;&nbsp;
    <a href="https://api.dpccgaming.xyz/guardian"><img src="docs/partners/guardian-setup.webp" alt="Claude-Guardian setup service and Skill website" width="380" /></a><br />
    <sub><b>Left · DPCC API</b>: Don't want to set things up yourself? Click to open ｜ <b>Right · Setup & Website</b>: Done-for-you setup and Skill website — click to open</sub>
  </p>
</div>

## Capabilities

| Capability | What it covers |
| --- | --- |
| 🧭 **Routes & fixed egress** | Choose between Local / VM / VPS; compare clean proxy services, self-built proxies (`3x-ui` prompt + 17 VPS reports), and shared residential lines |
| 📝 **Signup, payment & pacing** | Payment candidates by region/budget; beginner combo, Free → Pro → Max intervals, quota & concurrency; iOS/Android checklist & ban-appeal template |
| 🖥️ **Runtime & firewalls** | Local (Clash TUN/DNS, Windows firewall prompts, Mac PF script [accepted](skills/claude-guardian/references/local-firewall-prompts.md#mac)), VM (Omarchy/macOS + `nftables`), VPS (Ubuntu `Xvfb + noVNC` / Windows 4 vCPU 8 GB via `official Windows RDP`) |
| 🔒 **Whole-machine IPv4 egress** | Strict TUN routing, IPv6 block, DNS/UDP/failure drills; `egress_verifier.py` rules from observed evidence without echoing IPs |
| 📈 **Triage, tuning & cleanup** | `403`/`429`/`529` & leak triage; step-by-step SSH/Realm/BBR tuning with rollback; recoverable isolation of old Claude data, proxy/VPN logs & disallowed tools (leaves code, Git & Codex untouched) |
| 📚 **State machine & citations** | Conditional interview scoped to your route with cited sources; optional search on Linux.do, NodeSeek, IDC Flare, V2EX, Reddit & X with dates |

## Ground rules

- **Money and accounts are yours:** you handle payments, signups, logins, KYC, and OAuth yourself.
- **No credentials needed:** never share IPs, subscription links, passwords, UUIDs, or full configs.
- **No Claude during prep:** do not launch, log into, or contact Claude before setup is ready.
- **Adapted to your environment:** tested on the author's Mac, Windows, VM, and VPS; the Agent checks your versions first, adapts, and rolls back on failure.
- **No ban guarantees:** pricing and enforcement change fast—check official pages before buying.

## Tiered authorization

Only critical steps require your confirmation (see [authorization tiers](skills/claude-guardian/references/authorization-tiers.md)); approvals are recorded from your chat replies:

| Tier | What you do | Includes |
| --- | --- | --- |
| 🟢 **A: do within scope** | Confirm scope once after picking a route | Read-only diagnostics, research, proposals, dry runs |
| 🟡 **B: approve plan once** | Approve one plan; Agent runs and undoes on failure | Installing clients, allow rules, foreground forwarding, temporary BBR, TUN |
| 🔴 **C: confirm on the spot** | Agent pauses until you confirm | Default-outbound block, enabling firewalls, SSH edits, persistent kernel changes, cleanup, money/accounts, credentials, org devices, touching Claude |

## Quick start

### 1. Install the Skill

Requires Codex with Skills support and **Python 3.10+** (no auto-installed dependencies; docs are readable standalone, optional PyYAML only for some static YAML checks).

On macOS / Linux (skip `git clone` if you already have the repo):

```bash
git clone https://github.com/DUNHKpcc/Claude-Guardian.git
(
  set -eu
  skill_root="$HOME/.codex/skills"
  mkdir -p "$skill_root"
  if [ -e "$skill_root/claude-guardian" ] || [ -L "$skill_root/claude-guardian" ]; then
    printf '%s\n' 'Target exists; stopping. Inspect and back up the existing Skill, then migrate by hand.' >&2
    exit 1
  fi
  cp -R Claude-Guardian/skills/claude-guardian "$skill_root/claude-guardian"
)
```

- **Windows:** copy `skills\claude-guardian` into `%USERPROFILE%\.codex\skills\claude-guardian` (back up and migrate manually if a folder already exists).
- **Updates:** each session runs read-only `scripts/update_check.py check` against `main` and updates with backup only after your approval (see [Skill updates](skills/claude-guardian/references/skill-update.md)).

### 2. Start in Codex

```text
$claude-guardian
I'm preparing my first Claude subscription, on a Mac. Compare local and VM first, then decide how to check.
```

**Flow:** state your goal → pick local / VM / VPS → share available network resources → confirm check scope → inspect → approve by tier. Stopping at comparisons touches nothing.

| Goal | Example prompt |
| --- | --- |
| First subscription | "I'm on Windows and preparing my first subscription. Explain what needs confirming, then decide the route." |
| Verify local proxy | "I'm using this locally and the proxy config is imported. Help me confirm it is in effect." |
| Compare routes | "Compare VM and VPS. Don't check any device or deploy anything yet." |
| Triage an error | "Claude Code is erroring. Gather the existing evidence, then give the smallest fix." |

## Routes

The three routes are parallel options (using a VPS as a network exit is not the VPS route). If the target machine already runs an Agent, work directly on it.

| Route | Best for | Core docs |
| --- | --- | --- |
| **Local** `Clash` `PF` `Windows Firewall` | Running directly on your Mac / Windows (default) | [Local Clash & firewall](skills/claude-guardian/references/local-firewall-prompts.md) · [Egress sources](skills/claude-guardian/references/egress-ip-options.md) · [Remote assistance](skills/claude-guardian/references/local-advanced-route.md) |
| **VM** `Omarchy` `macOS` `nftables` | Isolated workspace inside a VM | [VM guide](skills/claude-guardian/references/vm-guidance.md) · [Advanced route (reverse tunnel/recovery)](skills/claude-guardian/references/advanced-route.md) |
| **VPS** `Ubuntu 24.04` `Windows 4C8G` `RDP` | Remote dev machine (Ubuntu `Xvfb + noVNC` / Windows 4 vCPU 8 GB via `official Windows RDP`) | [VPS guide](skills/claude-guardian/references/vps-guidance.md) |

- **Cleanup & boundaries:** [macOS](skills/claude-guardian/references/cleanup-cli-usage.md) / [Windows PowerShell](skills/claude-guardian/references/windows-cleanup.md) / [Linux](skills/claude-guardian/references/linux-cleanup.md), [trace cleanup](skills/claude-guardian/references/trace-cleanup.md), [illegal tools cleanup](skills/claude-guardian/references/illegal-tools-cleanup.md); full rules in [contact and authorization boundaries](skills/claude-guardian/references/contact-and-safety.md) and [environment entry](docs/environment-entry-decision.md).

<a id="documentation"></a>
## Documentation (see Wiki for details)

| Topic | Links |
| --- | --- |
| **Start & overview** | [**Wiki**](https://github.com/DUNHKpcc/Claude-Guardian/wiki) · [Skill entry](skills/claude-guardian/SKILL.md) · [Local, VM & VPS](skills/claude-guardian/references/routes-and-platforms.md) |
| **Accounts & payments** | [Accounts & payment prep](skills/claude-guardian/references/accounts-and-payments.md) · [Signup & pacing](skills/claude-guardian/references/account-onboarding.md) · [Mobile anti-ban](skills/claude-guardian/references/mobile-guidance.md) · [Ban appeal](skills/claude-guardian/references/ban-appeal.md) |
| **Network & tuning** | [Fixed egress IP](skills/claude-guardian/references/egress-ip-options.md) · [Route optimization](skills/claude-guardian/references/line-optimization.md) · [Network & remedies](skills/claude-guardian/references/network-and-remedies.md) |
| **Incidents & tools** | [Incidents & cleanup](skills/claude-guardian/references/incidents-and-integrations.md) · [Environment dashboard](docs/environment-dashboard.md) · [Rules extension](docs/rules-extension-plan.md) |
| **Source originals** | [Source library](skills/claude-guardian/references/source-library.md) (keeps original attribution & licenses) |

## Development & verification

```sh
python3 -m unittest discover -s tests -v
python3 -m compileall -q skills/claude-guardian/scripts
python3 tools/package_skill.py --help
```

Tests use synthetic data only across Linux, macOS, and Windows CI. See [CHANGELOG](CHANGELOG.md), [decision log](docs/decisions.md), and submit real-machine feedback via [device report](https://github.com/DUNHKpcc/Claude-Guardian/issues/new?template=device-report.yml).

<details>
<summary><strong>Developers: CLI entry points</strong></summary>

Run from the repo root (on Windows use `py -3`):

- `python3 skills/claude-guardian/scripts/interview_cli.py --target-ref laptop-a --account-ref account-a` — full interview & resume ([notes](docs/interview-resume.md))
- `python3 skills/claude-guardian/scripts/guardian.py --help` — simplified interview, checks, offline analysis & plans
- `python3 skills/claude-guardian/scripts/network_check.py run --target-ref laptop-a` — network check & failure drill
- `python3 skills/claude-guardian/scripts/egress_verifier.py check --input evidence.json` — whole-machine IPv4-only ruling

Full list (`status_dashboard.py`, `inventory_cli.py`, `repair_cli.py`, `recovery_cli.py`, `cleanup_cli.py`, etc.) in [scripts index](skills/claude-guardian/references/scripts-index.md); contracts & recovery in [inventory notes](docs/inventory-cli.md) and [offline recovery](docs/offline-recovery.md).

</details>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=DUNHKpcc/Claude-Guardian&type=Date)](https://www.star-history.com/?repos=DUNHKpcc%2FClaude-Guardian&type=date)

## Community & license

- **Telegram:** [https://t.me/+q4D4_Qf_FIs5NDk1](https://t.me/+q4D4_Qf_FIs5NDk1) · **QQ:** Group 1 `1124987353` (full) · Group 2 `1048450370`
- **Feedback:** report bugs via [Issues](https://github.com/DUNHKpcc/Claude-Guardian/issues) with OS, version, and repro steps—never post accounts, credentials, subscription links, or full configs.

Code is licensed **[GPL-3.0-only](LICENSE)**; bundled sources retain their own attribution and license notices.
