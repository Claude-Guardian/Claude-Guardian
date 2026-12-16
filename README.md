<div align="center">

# Claude-Guardian

<img width="1920" height="1080" alt="claude-guardian-cover-16x9" src="https://github.com/user-attachments/assets/f5ed41fb-44ac-4f68-8acc-e2d0de76e921" />

**Agent 带着真实经验，陪你把 Claude 的使用环境准备好、查清楚、用着不烧心。不要碰代过 KYC（定制除外）、成品号、代充、成品邮箱！**

订阅前准备 · 账号与节奏 · 固定出口 IP · 本机 / VM / VPS · 防火墙与线路优化 · 分级授权

<p>
  <a href="https://trendshift.io/repositories/315286?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-315286" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/315286/daily?language=Python" alt="DUNHKpcc%2FClaude-Guardian | Trendshift" width="250" height="55"/></a>
  <a href="https://trendshift.io/repositories/315286?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-315286" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/315286/daily" alt="DUNHKpcc%2FClaude-Guardian | Trendshift" width="250" height="55"/></a>
</p>

<p>
  <b>平台</b>
  <img alt="macOS" src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" />
  <img alt="Windows" src="https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white" />
  <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu%2024.04-E95420?style=flat-square&logo=ubuntu&logoColor=white" />
  <img alt="Omarchy / Arch Linux" src="https://img.shields.io/badge/Omarchy%20%2F%20Arch-1793D1?style=flat-square&logo=archlinux&logoColor=white" />
</p>

<p>
  <b>网络与代理</b>
  <img alt="Clash Verge Rev" src="https://img.shields.io/badge/Clash%20Verge%20Rev-6C5CE7?style=flat-square" />
  <img alt="Mihomo" src="https://img.shields.io/badge/Mihomo-0F766E?style=flat-square" />
  <img alt="FlClash" src="https://img.shields.io/badge/FlClash-0284C7?style=flat-square" />
  <img alt="3x-ui" src="https://img.shields.io/badge/3x--ui-F59E0B?style=flat-square" />
  <img alt="nftables" src="https://img.shields.io/badge/nftables-DC2626?style=flat-square&logo=linux&logoColor=white" />
  <img alt="Windows Firewall" src="https://img.shields.io/badge/Windows%20Firewall-0078D4?style=flat-square" />
  <img alt="PF" src="https://img.shields.io/badge/macOS%20PF-475569?style=flat-square" />
  <img alt="TUN" src="https://img.shields.io/badge/TUN-fail--closed-16A34A?style=flat-square" />
  <img alt="IPv4 only" src="https://img.shields.io/badge/IPv4__ONLY-policy-16A34A?style=flat-square" />
</p>

**中文** · [English](README.en.md) · [日本語](README.ja.md)

[核心能力](#核心能力) · [几条底线](#几条底线) · [分级授权](#分级授权) · [快速开始](#快速开始) · [运行路线](#运行路线) · [文档导航](#文档导航)

[GPL-3.0-only](LICENSE) · [更新记录](CHANGELOG.md) · [决策记录](docs/decisions.md) · [反馈问题](https://github.com/DUNHKpcc/Claude-Guardian/issues) · [LINUX DO](https://linux.do)

</div>

---

Claude-Guardian 是一个给 Agent 用的 Skill：把实战经验、结构化资料与脚本交给 Agent，按你的系统、网络与目标带你一步步配好订阅、账号、固定出口和运行环境；高风险动作由你拍板。

## Partners

<div align="center">
  <p>
    <a href="https://www.adspower.net/share/PcqC78"><img src="docs/partners/adspower.jpg" alt="AdsPower 指纹浏览器 · 独立浏览器环境" width="780" /></a><br />
    AdsPower 指纹浏览器 · “一窗口一账号一 IP” 独立环境，降低封号风险。2027-04-30 前通过邀请链接注册可免费领 <b>10 环境周卡</b>（客户端左下角「免费试用」激活）；优惠码 <code>PcqC78</code> 首订 30 天 9 折、其余套餐折上 95 折（12 月大促 360 天最低 5 折），点击图片即可跳转
  </p>
  <p>
    <a href="https://proxylane.dev/?r=xrrkv5c14udx9pfz41f62icz"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/partners/proxylane-zh-dark.png"><img src="docs/partners/proxylane-zh-light.png" alt="ProxyLane · Claude 专用静态住宅 IP" width="780" /></picture></a><br />
    ProxyLane · Claude 专用独享静态住宅 IP，原生 ISP，严格筛查 IP 和子网，优惠码：<code>GUARDIAN30</code>（静态 IP 7 折），点击图片即可跳转
  </p>
  <p>
    <a href="https://api.dpccgaming.xyz"><img src="docs/partners/dpcc-api.webp" alt="DPCC API" width="380" /></a>&nbsp;&nbsp;
    <a href="https://api.dpccgaming.xyz/guardian"><img src="docs/partners/guardian-setup.webp" alt="Claude-Guardian 代搭建 · Skill 官网" width="380" /></a><br />
    <sub><b>左 · DPCC API</b>：懒得自己配环境？试试满血 Claude ｜ <b>右 · 代搭建 / Skill 官网</b>：不想自己搭？点击图片跳转</sub>
  </p>
  <p>
    <a href="https://api.dpccgaming.xyz/guardian/services?category=mac_mini"><img src="docs/partners/mac-mini.png" alt="海外 Mac mini 托管 · 远程连接使用 Claude" width="380" /></a>&nbsp;&nbsp;
    <a href="https://www.qsu.hk/aff/WQWMVWIF"><img src="docs/partners/qiansu.png" alt="千宿网络 · 源头自营双 ISP 住宅 VPS" width="380" /></a><br />
    <sub><b>左 · 海外 Mac mini 托管</b>：无需担心 KYC 和封号，远程连接使用 Claude ｜ <b>右 · 千宿网络</b>：源头自营双 ISP 纯净住宅 VPS，优惠码：<code>qsuyun888</code></sub>
  </p>
</div>

## 核心能力

| 能力 | 做什么 |
| --- | --- |
| 🧭 **路线与固定出口** | 对比本机 / VM / VPS 路线；梳理纯净机场、自建梯（`3x-ui` 简版提示 + 17 份 VPS 推荐）与家宽拼车的优缺点 |
| 📝 **注册、支付与防封** | 按地区和预算选支付方式；新手试错组合、邮箱与 Free → Pro → Max 养号节奏、额度与并发；iOS / Android 防封与封号申诉模板 |
| 🖥️ **环境与防火墙** | 本机（Clash TUN/DNS、Windows 防火墙引导、Mac PF 脚本[已验收](skills/claude-guardian/references/local-firewall-prompts.md#mac)）、VM（Omarchy / macOS + `nftables`）、VPS（Ubuntu `Xvfb + noVNC` / Windows 4核8G `Windows 官方 RDP 远程桌面`） |
| 🔒 **整机 IPv4 统一出口** | 严格 TUN 路由、禁 IPv6、DNS/UDP/故障演练取证；`egress_verifier.py` 按实测证据判定结果且不回显 IP |
| 📈 **诊断、优化与清理** | `403`/`429`/`529` 与凭据排查；SSH 动态转发、Realm 中转、BBR 逐项调优并保留回滚；旧设备残留、代理/VPN 日志与违规扩展的可恢复隔离清理（不动源码、Git 与 Codex） |
| 📚 **状态机与随答出处** | 条件式访谈只问当前路线相关问题并自动附资料；必要时可检索 Linux.do、NodeSeek、IDC Flare、V2EX、Reddit、X 并标注来源与日期 |

## 几条底线

- **钱和账号你来：**付款、注册、登录、KYC、OAuth 始终由你本人完成。
- **不交凭据：**不收集 IP、订阅链接、密码、UUID 或完整配置。
- **准备期不碰 Claude：**就绪前不启动客户端、不登录、不访问其服务。
- **按你的环境调整：**教程和脚本已在 Mac、Windows、VM、VPS 实测；Agent 会先核对你的环境差异再执行，出错可回滚。
- **不承诺免封：**平台风控和价格变化快，购买前请核对官方页面。

## 分级授权

只有关键节点才需要你拍板（详见[分级授权](skills/claude-guardian/references/authorization-tiers.md)），确认均以对话回复为准：

| 档位 | 你要做什么 | 包含什么 |
| --- | --- | --- |
| 🟢 **A 范围内自行做** | 确定路线后确认一次范围 | 只读诊断、查资料、出方案、预演 |
| 🟡 **B 整个计划批准一次** | 批准计划，Agent 连续执行，失败撤销 | 装客户端、加允许规则、前台转发、临时切 BBR、装 TUN |
| 🔴 **C 必须当场确认** | 到这一步 Agent 暂停等你确认 | 切默认出站为阻止、启防火墙、改 SSH、持久化内核参数、清理数据、账号与钱、凭据、组织设备、接触 Claude |

## 快速开始

### 1. 安装 Skill

需要支持 Skills 的 Codex 与 **Python 3.10+**（项目不自动安装依赖；文档可直接阅读，部分静态 YAML 功能需可选 PyYAML）。

macOS / Linux 在 Bash 中运行（已有仓库则跳过 `git clone`）：

```bash
git clone https://github.com/DUNHKpcc/Claude-Guardian.git
(
  set -eu
  skill_root="$HOME/.codex/skills"
  mkdir -p "$skill_root"
  if [ -e "$skill_root/claude-guardian" ] || [ -L "$skill_root/claude-guardian" ]; then
    printf '%s\n' '目标已存在，停止安装；请先检查并备份现有 Skill，再手动迁移。' >&2
    exit 1
  fi
  cp -R Claude-Guardian/skills/claude-guardian "$skill_root/claude-guardian"
)
```

- **Windows**：下载或克隆仓库，将 `skills\claude-guardian` 完整复制到 `%USERPROFILE%\.codex\skills\claude-guardian`（若已存在先备份再手动迁移）。
- **更新**：每次启动时 Agent 会只读运行 `scripts/update_check.py check` 比对 `main`，经你同意并备份自定义改动后更新（见 [Skill 更新](skills/claude-guardian/references/skill-update.md)）。

### 2. 开始对话

```text
$claude-guardian
我第一次准备订阅 Claude，使用 Mac。先帮我比较本机和 VM，再决定怎么检查。
```

**流程：**说清目标 → 选本机 / VM / VPS → 说明网络资源 → 确认检查范围 → 检查 → 按档位批准。只比较方案时不会改动设备。

| 场景 | 可以这样说 |
| --- | --- |
| 准备首次订阅 | “我用 Windows，第一次准备订阅。先说明需要确认什么，再决定运行路线。” |
| 检查本机代理 | “这次在本机使用，代理配置已经导入。帮我确认配置是否生效。” |
| 仅比较路线 | “帮我比较 VM 和 VPS，先不要检查设备或部署服务。” |
| 排查已有报错 | “当前 Claude Code 报错。先整理已有证据，再给最小修复建议。” |

## 运行路线

三条路线为并列选择（把 VPS 当网络出口不等于选 VPS 路线）；目标机已有 Agent 则直接在该机操作。

| 路线 | 适合谁 | 核心文档 |
| --- | --- | --- |
| **本机** `Clash` `PF` `Windows Firewall` | 直接在自己的 Mac / Windows 上用（默认推荐） | [本机的 Clash 与防火墙](skills/claude-guardian/references/local-firewall-prompts.md) · [出口来源](skills/claude-guardian/references/egress-ip-options.md) · [异机协助](skills/claude-guardian/references/local-advanced-route.md) |
| **VM** `Omarchy` `macOS` `nftables` | 在虚拟机建独立工作环境 | [VM 指引](skills/claude-guardian/references/vm-guidance.md) · [进阶路线（反向隧道/自愈）](skills/claude-guardian/references/advanced-route.md) |
| **VPS** `Ubuntu 24.04` `Windows 4C8G` `RDP` | 把远程服务器当开发机（Ubuntu `Xvfb + noVNC` / Windows 4核8G `Windows 官方 RDP 远程桌面`） | [VPS 指引](skills/claude-guardian/references/vps-guidance.md) |

- **清理与边界**：旧机清理见 [macOS](skills/claude-guardian/references/cleanup-cli-usage.md) / [Windows PowerShell](skills/claude-guardian/references/windows-cleanup.md) / [Linux](skills/claude-guardian/references/linux-cleanup.md)，换环境 traces 见[环境痕迹清理](skills/claude-guardian/references/trace-cleanup.md)，违规扩展见[非法工具清理](skills/claude-guardian/references/illegal-tools-cleanup.md)；完整规则见[接触与授权边界](skills/claude-guardian/references/contact-and-safety.md)和[环境入口与路线边界](docs/environment-entry-decision.md)。

<a id="文档导航"></a>
## 文档导航（详细见wiki）

| 主题 | 文档 |
| --- | --- |
| **入门与总览** | [**Wiki**](https://github.com/DUNHKpcc/Claude-Guardian/wiki) · [Skill 入口](skills/claude-guardian/SKILL.md) · [本机、VM 与 VPS](skills/claude-guardian/references/routes-and-platforms.md) |
| **账号与支付** | [账号与支付准备](skills/claude-guardian/references/accounts-and-payments.md) · [注册与养号节奏](skills/claude-guardian/references/account-onboarding.md) · [手机端防封](skills/claude-guardian/references/mobile-guidance.md) · [封号申诉](skills/claude-guardian/references/ban-appeal.md) |
| **网络与线路** | [固定出口来源](skills/claude-guardian/references/egress-ip-options.md) · [线路优化](skills/claude-guardian/references/line-optimization.md) · [网络与修复建议](skills/claude-guardian/references/network-and-remedies.md) |
| **异常与清理** | [异常与清理总览](skills/claude-guardian/references/incidents-and-integrations.md) · [环境状态面板](docs/environment-dashboard.md) · [规则扩展候选](docs/rules-extension-plan.md) |
| **资料原件** | [来源资料库](skills/claude-guardian/references/source-library.md)（保留原有署名与许可，回答时按需引用） |

## 开发与验证

```sh
python3 -m unittest discover -s tests -v
python3 -m compileall -q skills/claude-guardian/scripts
python3 tools/package_skill.py --help
```

测试仅使用合成数据，CI 覆盖 Linux / macOS / Windows。变更见 [CHANGELOG](CHANGELOG.md)，架构取舍见[决策记录](docs/decisions.md)，真实环境使用反馈请提交[真机使用反馈](https://github.com/DUNHKpcc/Claude-Guardian/issues/new?template=device-report.yml)。

<details>
<summary><strong>开发者：命令行入口索引</strong></summary>

以下命令从仓库根目录执行（Windows 可用 `py -3`）：

- `python3 skills/claude-guardian/scripts/interview_cli.py --target-ref laptop-a --account-ref account-a` — 完整访谈与续接（见[访谈说明](docs/interview-resume.md)）
- `python3 skills/claude-guardian/scripts/guardian.py --help` — 简化访谈、本机检查、离线分析与计划
- `python3 skills/claude-guardian/scripts/network_check.py run --target-ref laptop-a` — 网络基础检测与故障演练
- `python3 skills/claude-guardian/scripts/egress_verifier.py check --input evidence.json` — 整机 IPv4-only 判定

完整脚本列表（含 `status_dashboard.py`、`inventory_cli.py`、`repair_cli.py`、`recovery_cli.py`、`cleanup_cli.py` 等）见 [脚本索引](skills/claude-guardian/references/scripts-index.md)，契约与恢复见[清单说明](docs/inventory-cli.md)与[离线恢复](docs/offline-recovery.md)。

</details>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=DUNHKpcc/Claude-Guardian&type=Date)](https://www.star-history.com/?repos=DUNHKpcc%2FClaude-Guardian&type=date)

## 交流与许可

- **Telegram 频道：** [https://t.me/+q4D4_Qf_FIs5NDk1](https://t.me/+q4D4_Qf_FIs5NDk1)
- **QQ 群：** 一群 `1124987353`（已满） · 二群 `1048450370`（答案：`DUNHKPcc`；不想动手可联系群管理 1 对 1 定制方案 / 代部署）
- **反馈与贡献：** 请通过 [Issues](https://github.com/DUNHKpcc/Claude-Guardian/issues) 提交系统、版本与复现步骤，切勿上传账号、凭据、订阅链接或完整配置。

代码采用 **[GPL-3.0-only](LICENSE)**，随包资料保留原署名与许可声明。
