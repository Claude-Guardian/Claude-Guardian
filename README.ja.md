<div align="center">

# Claude-Guardian

**実体験を携えた Agent が、Claude の利用環境の準備・確認・安定化を手伝います。**

サブスク前の準備 · アカウント運用 · 固定出口 IP · ローカル / VM / VPS · ファイアウォールと回線最適化 · 段階的な承認

<p>
  <a href="https://trendshift.io/repositories/315286?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-315286" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/315286/daily?language=Python" alt="DUNHKpcc%2FClaude-Guardian | Trendshift" width="250" height="55"/></a>
  <a href="https://trendshift.io/repositories/315286?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-315286" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/315286/daily" alt="DUNHKpcc%2FClaude-Guardian | Trendshift" width="250" height="55"/></a>
</p>

[中文](README.md) · [English](README.en.md) · **日本語**

[できること](#できること) · [基本原則](#基本原則) · [段階的な承認](#段階的な承認) · [クイックスタート](#クイックスタート) · [ルート](#ルート) · [ドキュメント](#ドキュメント)

[GPL-3.0-only](LICENSE) · [変更履歴](CHANGELOG.md) · [決定記録](docs/decisions.md) · [問題を報告](https://github.com/DUNHKpcc/Claude-Guardian/issues)

</div>

---

Claude-Guardian は Agent 向けの Skill です。実体験・資料ライブラリ・スクリプトを Agent に渡し、あなたの環境に合わせてサブスクリプション、アカウント、固定出口、実行環境の準備を段階的に支援します。高リスクな操作は常にあなたが判断します。

> 原文は中国語の [README.md](README.md) です。内容が異なる場合は中国語版が優先されます。`skills/` 以下の資料ライブラリは中国語です。

## パートナー

<div align="center">
  <p>
    <a href="https://www.adspower.net/share/PcqC78"><img src="docs/partners/adspower.jpg" alt="AdsPower アンチディテクトブラウザ · 独立ブラウザ環境" width="780" /></a><br />
    AdsPower アンチディテクトブラウザ · 「1 ウィンドウ 1 アカウント 1 IP」の独立環境で BAN リスクを低減。2027-04-30 までに紹介リンクから登録すると <b>10 環境・7 日間無料体験</b>（クライアント左下の「無料体験」で有効化）。コード <code>PcqC78</code> で初回 30 日プラン 10% オフ・その他プランさらに 5% オフ（12 月セール 360 日最大 50% オフ）。画像をクリックで移動します。
  </p>
  <p>
    <a href="https://proxylane.dev/go/cg"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/partners/proxylane-ja-dark.png"><img src="docs/partners/proxylane-ja-light.png" alt="ProxyLane · Claude 用固定住宅 IP" width="780" /></picture></a><br />
    ProxyLane · Claude 用の専有固定住宅 IP。ネイティブ ISP、IP とサブネットを厳格審査。コード <code>GUARDIAN30</code> で固定 IP が 30% オフ。画像をクリックで移動します。
  </p>
  <p>
    <a href="https://api.dpccgaming.xyz"><img src="docs/partners/dpcc-api.webp" alt="DPCC API" width="380" /></a>&nbsp;&nbsp;
    <a href="https://api.dpccgaming.xyz/guardian"><img src="docs/partners/guardian-setup.webp" alt="Claude-Guardian 設定代行サービスと Skill ウェブサイト" width="380" /></a><br />
    <sub><b>左 · DPCC API</b>：自分で設定したくない場合はこちら ｜ <b>右 · 設定代行 / 公式サイト</b>：設定代行サービスと Skill ウェブサイトはこちら</sub>
  </p>
</div>

## できること

| 機能 | 内容 |
| --- | --- |
| 🧭 **ルートと固定出口** | ローカル / VM / VPS の比較選択；クリーンなプロキシ・自前構築（`3x-ui` プロンプト + VPS 推奨レポート 17 本）・共有住宅回線の比較 |
| 📝 **登録・支払い・運用ペース** | 地域や予算に合う支払い候補；初心者向け推奨構成、Free → Pro → Max の間隔と利用枠；モバイル（iOS / Android）対策と異議申し立てテンプレート |
| 🖥️ **環境とファイアウォール** | ローカル（Clash TUN/DNS、Windows ファイアウォール案内、Mac PF スクリプト[受け入れ済み](skills/claude-guardian/references/local-firewall-prompts.md#mac)）、VM（Omarchy / macOS + `nftables`）、VPS（Ubuntu `Xvfb + noVNC` / Windows 4 コア 8 GB `Windows 公式 RDP リモートデスクトップ`） |
| 🔒 **マシン全体の IPv4 統一出口** | 厳格な TUN ルーティング、IPv6 遮断、DNS/UDP/障害訓練の証拠確認；`egress_verifier.py` が IP を表示せず判定 |
| 📈 **切り分け・最適化・整理** | `403`/`429`/`529` と漏洩の切り分け；SSH / Realm / BBR の段階的最適化とロールバック；残存データ・プロキシログ・違法ツールの復元可能な隔離（コード・Git・Codex は対象外） |
| 📚 **状態機械と出典明記** | 条件付きヒアリングで選択ルートに沿った質問のみ実施し出典を添付；Linux.do、NodeSeek、IDC Flare、V2EX、Reddit、X の日付付き検索にも対応 |

## 基本原則

- **お金とアカウントはあなたのもの：** 支払い、登録、ログイン、KYC、OAuth はご自身で行います。
- **認証情報は不要：** IP、サブスクリプションリンク、パスワード、UUID、設定全体は渡しません。
- **準備中は Claude に触れない：** 準備が整うまで起動・ログイン・接続を行いません。
- **あなたの環境に合わせる：** 作者の Mac / Windows / VM / VPS で検証済み。Agent が差異を確認して調整し、失敗時はロールバックします。
- **BAN されない保証はありません：** 価格や規約は変わるため購入前に公式ページを確認してください。

## 段階的な承認

重要な手順でのみあなたの確認を求めます（詳細は[承認の段階](skills/claude-guardian/references/authorization-tiers.md)）。承認は会話内の返信で記録されます：

| 段階 | あなたがすること | 対象 |
| --- | --- | --- |
| 🟢 **A：範囲内で実行** | ルート決定後に範囲を一度確認 | 読み取り専用診断、調査、提案、ドライラン |
| 🟡 **B：計画全体を一度承認** | 計画を承認し連続実行（失敗時は復元） | クライアント導入、許可ルール、フォアグラウンド転送、一時的な BBR、TUN |
| 🔴 **C：その場で確認** | Agent が一時停止し確認を待つ | デフォルト送信遮断、ファイアウォール有効化、SSH 変更、永続カーネル変更、クリーンアップ、お金とアカウント、認証情報、組織端末、Claude 接続 |

## クイックスタート

### 1. Skill をインストール

Skills 対応 Codex と **Python 3.10+** が必要です（依存を自動インストールせず、資料は単体でも読めます。一部の静的 YAML 検査には任意の PyYAML が必要です）。

macOS / Linux（リポジトリがある場合は `git clone` を省略）：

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

- **Windows：** `skills\claude-guardian` を `%USERPROFILE%\.codex\skills\claude-guardian` にコピーしてください（既存フォルダがある場合は先にバックアップして手動移行）。
- **更新：** 開始時に `scripts/update_check.py check` が `main` と読み取り専用比較を行い、承認とバックアップ後に更新します（[Skill の更新](skills/claude-guardian/references/skill-update.md)）。

### 2. Codex で始める

```text
$claude-guardian
初めて Claude のサブスクリプションを準備しています。Mac を使っています。まずローカルと VM を比較してから、どう確認するか決めてください。
```

**流れ：** 目的を伝える → ローカル / VM / VPS を選ぶ → ネットワーク資源を説明 → 確認範囲を承認 → 確認 → 段階ごとに承認。比較だけで止めれば端末は変更されません。

| やりたいこと | 伝え方の例 |
| --- | --- |
| 初回サブスク準備 | 「Windows を使っていて、初めてのサブスクリプションを準備しています。確認が必要なことを説明してから、ルートを決めてください。」 |
| ローカルプロキシ確認 | 「ローカルで使っていて、プロキシ設定はインポート済みです。有効になっているか確認を手伝ってください。」 |
| ルートの比較 | 「VM と VPS を比較してください。まだデバイスの確認やデプロイはしないでください。」 |
| エラーの切り分け | 「Claude Code でエラーが出ています。既存の証拠を集めてから、最小限の修正を提示してください。」 |

## ルート

3 つのルートは並列の選択肢です（VPS を出口に使うことは VPS ルートの選択とは別です）。対象マシンに既に Agent がある場合はそのマシン上で作業してください。

| ルート | 向いている人 | 主な資料 |
| --- | --- | --- |
| **ローカル** `Clash` `PF` `Windows Firewall` | 自分の Mac / Windows を直接使う（推奨） | [ローカル Clash とファイアウォール](skills/claude-guardian/references/local-firewall-prompts.md) · [出口の入手元](skills/claude-guardian/references/egress-ip-options.md) · [リモート支援拡張](skills/claude-guardian/references/local-advanced-route.md) |
| **VM** `Omarchy` `macOS` `nftables` | VM 内に独立した環境を作る | [VM ガイド](skills/claude-guardian/references/vm-guidance.md) · [上級ルート（リバーストンネル/復旧）](skills/claude-guardian/references/advanced-route.md) |
| **VPS** `Ubuntu 24.04` `Windows 4C8G` `RDP` | リモートサーバーを開発マシンにする（Ubuntu `Xvfb + noVNC` / Windows 4 コア 8 GB `Windows 公式 RDP リモートデスクトップ`） | [VPS ガイド](skills/claude-guardian/references/vps-guidance.md) |

- **クリーンアップと境界：** [macOS](skills/claude-guardian/references/cleanup-cli-usage.md) / [Windows PowerShell](skills/claude-guardian/references/windows-cleanup.md) / [Linux](skills/claude-guardian/references/linux-cleanup.md)、[痕跡クリーンアップ](skills/claude-guardian/references/trace-cleanup.md)、[違法ツールのクリーンアップ](skills/claude-guardian/references/illegal-tools-cleanup.md)；ルール全体は[接触と承認の境界](skills/claude-guardian/references/contact-and-safety.md)と[環境の入口](docs/environment-entry-decision.md)を参照。

<a id="ドキュメント"></a>
## ドキュメント（詳細は Wiki を参照）

| トピック | リンク |
| --- | --- |
| **はじめに** | [**Wiki**](https://github.com/DUNHKpcc/Claude-Guardian/wiki) · [Skill のエントリ](skills/claude-guardian/SKILL.md) · [ローカル・VM・VPS](skills/claude-guardian/references/routes-and-platforms.md) |
| **アカウントと支払い** | [アカウントと支払い準備](skills/claude-guardian/references/accounts-and-payments.md) · [登録と利用ペース](skills/claude-guardian/references/account-onboarding.md) · [モバイル対策](skills/claude-guardian/references/mobile-guidance.md) · [BAN 異議申し立て](skills/claude-guardian/references/ban-appeal.md) |
| **ネットワークと回線** | [固定出口 IP](skills/claude-guardian/references/egress-ip-options.md) · [回線最適化](skills/claude-guardian/references/line-optimization.md) · [ネットワークと対処法](skills/claude-guardian/references/network-and-remedies.md) |
| **障害とツール** | [インシデントと整理](skills/claude-guardian/references/incidents-and-integrations.md) · [環境ダッシュボード](docs/environment-dashboard.md) · [ルール拡張候補](docs/rules-extension-plan.md) |
| **資料原文** | [資料ライブラリ](skills/claude-guardian/references/source-library.md)（元の帰属表示とライセンスを保持） |

## 開発と検証

```sh
python3 -m unittest discover -s tests -v
python3 -m compileall -q skills/claude-guardian/scripts
python3 tools/package_skill.py --help
```

テストは合成データのみを使用し、CI は Linux / macOS / Windows で実行されます。[CHANGELOG](CHANGELOG.md)、[決定記録](docs/decisions.md)、および実機レポートは[デバイスレポート](https://github.com/DUNHKpcc/Claude-Guardian/issues/new?template=device-report.yml)へ。

<details>
<summary><strong>開発者向け：CLI エントリポイント</strong></summary>

リポジトリルートから実行します（Windows では `py -3`）：

- `python3 skills/claude-guardian/scripts/interview_cli.py --target-ref laptop-a --account-ref account-a` — 完全なヒアリングと再開（[メモ](docs/interview-resume.md)）
- `python3 skills/claude-guardian/scripts/guardian.py --help` — 簡易ヒアリング、確認、オフライン分析と計画
- `python3 skills/claude-guardian/scripts/network_check.py run --target-ref laptop-a` — ネットワーク確認と障害訓練
- `python3 skills/claude-guardian/scripts/egress_verifier.py check --input evidence.json` — マシン全体の IPv4 のみ判定

全スクリプト一覧（`status_dashboard.py`、`inventory_cli.py`、`repair_cli.py`、`recovery_cli.py`、`cleanup_cli.py` など）は[スクリプト索引](skills/claude-guardian/references/scripts-index.md)、仕様と復元は[インベントリメモ](docs/inventory-cli.md)と[オフライン復旧](docs/offline-recovery.md)を参照してください。

</details>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=DUNHKpcc/Claude-Guardian&type=Date)](https://www.star-history.com/?repos=DUNHKpcc%2FClaude-Guardian&type=date)

## コミュニティとライセンス

- **Telegram：** [https://t.me/+q4D4_Qf_FIs5NDk1](https://t.me/+q4D4_Qf_FIs5NDk1) · **QQ：** 1 群 `1124987353`（満員） · 2 群 `1048450370`
- **フィードバック：** バグ報告は OS・バージョン・再現手順を添えて [Issues](https://github.com/DUNHKpcc/Claude-Guardian/issues) へ。アカウント・認証情報・サブスクリンク・設定全体は記載しないでください。

コードは **[GPL-3.0-only](LICENSE)**、同梱資料は既存の帰属表示とライセンス表記を保持します。
