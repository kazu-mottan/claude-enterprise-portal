# Claude Enterprise ポータル

社内で Anthropic 社の Claude（Claude.ai / Claude Code / Claude API）を利用するメンバー向けのポータルサイトです。

---

## 構成

```
claude-enterprise-portal/
├── index.html                           # ポータルのメインページ
├── style.css                            # 共通スタイルシート
│
│── ── Claude 関連 ── ──
├── claude.html                          # Claude — プラン・使い方・データプライバシー
├── claude-responsible-use.html          # Responsible Use of Claude（同意書フォーム）
├── claude-security-standards.html       # セキュリティ基準 Claude版
├── claude-governance-policy.md          # Claude 利用ガバナンス・運用規程（JDLA準拠）
├── claude-data-privacy.md               # Claude データプライバシーポリシー
├── claude-user-guide.md                 # Claude 利用ガイド（全利用者向け）
├── claude-client-checklist.md           # Claude クライアントとの確認事項チェックリスト
│
│── ── ガバナンス・セキュリティ（共通） ── ──
├── governance-ai-design-template.md     # Responsible AI ガバナンス設計書テンプレート
├── secure-code-repository.md            # セキュアコードリポジトリガイド
│
│── ── サポート ── ──
├── support-email.html                   # サポートメール問い合わせ先・対応時間
└── chat-support.html                    # Chat 問い合わせ（Slack / Teams）
```

## コンテンツ

### ポータル（HTML）
- **トップページ** — Claude Enterprise の概要・活用シーン・はじめかた・FAQ・支援リンク
- **Claude** — プラン比較・データプライバシー・使い方・セットアップ
- **Responsible Use 同意書** — Claude 利用前に全員が提出する同意フォーム
- **セキュリティ基準（Claude版）** — Claude 固有のセキュリティルール（入力保護・生成物検証・プロンプトインジェクション対策・MCP/Agent 権限管理・監査）
- **サポートメール** — 問い合わせ先（技術／管理／セキュリティ／ポリシー）・優先度別の対応時間
- **Chat 問い合わせ** — Slack / Teams でのサポートチャンネル案内

### ドキュメント（Markdown）
- **Claude ガバナンス・運用規程** — JDLA準拠の全39条14章（禁止用途・利用範囲・データ入力・知的財産・品質管理・研修・インシデント対応）
- **Claude データプライバシー** — Team / Enterprise / 商用 API のデータ保護方針の詳細
- **Claude 利用ガイド** — 全利用者向けの利用手順・禁止事項・セットアップ
- **Claude クライアントチェックリスト** — クライアント案件で Claude を使う際の確認事項・トークスクリプト
- **Responsible AI ガバナンス設計書テンプレート** — ISO 42001 / NIST AI RMF / EU AI Act 対応の設計テンプレート
- **セキュアコードリポジトリ** — ブランチ保護・CodeQL・Dependabot 設定ガイド

## 対応プラン

| プラン | 業務利用 | 備考 |
|---|---|---|
| Claude Team | ✅ 許可 | 組織管理・学習不使用保証 |
| Claude Enterprise | ✅ 許可 | 拡張監査ログ・ZDR・SCIM 等 |
| Claude API（組織契約） | ✅ 許可 | Anthropic Commercial Terms 適用 |
| Claude Free / Pro / Max | ❌ 禁止 | 個人プランは業務不可 |

## ガバナンス準拠

- JDLA「生成AIの利用ガイドライン」第1.1版
- JDLA「AIガバナンス・エコシステム」第III期報告書
- AI事業者ガイドライン（総務省・経産省）
- 個人情報保護法
- NIST AI RMF 1.0
- OWASP LLM Top 10
- Anthropic Usage Policy / Commercial Terms / Privacy Policy

## 更新・管理

内容の変更は Pull Request 経由で行ってください。
お問い合わせは社内チケットシステム、または `claude-admin@example.com` までご連絡ください。

## 関連サイト

- [GitHub Enterprise ポータル](../github-enterprise-portal/) — GitHub Enterprise / Copilot 利用者向け
- [Anthropic Trust Center](https://trust.anthropic.com/)
- [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)
