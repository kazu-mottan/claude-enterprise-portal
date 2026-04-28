# Claude 利用ルール — 例示項目との対応表

> 「セキュリティインシデントが発生しないように、利用ルールを決めてほしい」という指摘に対し、
> 例示として挙げられた項目が本ポータルのどこに収録されているかを示すマッピング資料です。
> 社員以外の協働者（業務委託先・派遣社員等）も含めた周知に利用できます。

---

## 1. 入力情報の制限（ポリシー策定）

| 例示項目 | 該当箇所 | 主な内容 |
|---|---|---|
| **個人情報の入力禁止**（氏名・電話番号・住所等） | [claude-governance-policy.md 第12条](../claude-governance-policy.md) ／ [claude-user-guide.md §2](../claude-user-guide.md) ／ [claude-security-standards.html](../claude-security-standards.html) | 氏名・住所・電話番号・マイナンバー・要配慮個人情報を明示的に禁止 |
| **機密情報の入力制限**（パスワード・APIキー・未公開コード・顧客情報等） | 同上 | 認証情報、社外秘の独自ロジック、顧客の業務データ・契約情報を禁止 |
| **「入力してよい範囲」の定義** | [claude-governance-policy.md 第10条](../claude-governance-policy.md)（利用可能な機能）／ [claude-user-guide.md §3](../claude-user-guide.md)（生成物の扱い方） | Claude.ai／Code／API／MCP／Agent 等の機能別に許可・条件付き許可・禁止を明示 |

### 入力可否の早見表

| カテゴリ | 入力可否 | 補足 |
|---|---|---|
| 公開済みの汎用コード | ✅ 可 | OSS・社内公開リポジトリ等 |
| サンプルデータ・ダミーデータ | ✅ 可 | 個人情報・実顧客情報を含まないこと |
| 社内ドキュメント（公開区分） | ✅ 可 | 機密区分が「社内」までのもの |
| 社内ドキュメント（極秘・社外秘） | ❌ 不可 | プロジェクト責任者の事前承認を要する |
| 顧客から預かったコード・資料 | ❌ 原則不可 | 顧客の書面承認がある場合のみ可（[クライアント確認チェックリスト](../claude-client-checklist.md) を参照） |
| 個人情報・要配慮個人情報 | 🚫 全面禁止 | 氏名・連絡先・マイナンバー・病歴等 |
| 認証情報（APIキー・パスワード等） | 🚫 全面禁止 | 漏洩疑いがあれば即ローテーション＋報告 |

---

## 2. 技術的な対策（データ流出防止）

| 例示項目 | 該当箇所 | 主な内容 |
|---|---|---|
| **学習のオフ設定** | [claude-data-privacy.md「学習への不使用」](../claude-data-privacy.md) ／ [claude-governance-policy.md 第25条](../claude-governance-policy.md) | Team / Enterprise / 商用 API では契約上、学習に使用されないことを明記。個人プランの業務利用を禁止することで担保 |
| **`.claudeignore` 等の活用** | [claude-governance-policy.md 第13条](../claude-governance-policy.md)（Claude Code の除外設定）／ [claude-security-standards.html §1](../claude-security-standards.html) | `permissions` 設定・除外パターンで機密ディレクトリを参照対象から除外 |
| **Anthropic Console の必須設定** | [claude-governance-policy.md 第22条](../claude-governance-policy.md) | SSO・SCIM・許可ドメイン・監査ログ・MCP 承認制・API Key ローテーション等 |
| **シークレット管理** | [claude-security-standards.html §1](../claude-security-standards.html) | 環境変数・Secrets Manager 利用、pre-commit hook でシークレット検出 |
| **ZDR / リージョン選択** | [claude-data-privacy.md](../claude-data-privacy.md) | Enterprise で Zero Data Retention 契約・AWS Bedrock / GCP Vertex 経由のリージョン指定が可能 |

---

## 3. 社内運用・ガバナンス

| 例示項目 | 該当箇所 | 主な内容 |
|---|---|---|
| **利用者の権限管理** | [claude-governance-policy.md 第23条](../claude-governance-policy.md) ／ [claude-security-standards.html §5](../claude-security-standards.html) | シート・API Key を研修修了者のみに付与。最小権限で発行・他者貸与禁止 |
| **定期的な見直し** | [claude-governance-policy.md 第32条](../claude-governance-policy.md)（モニタリング指標）／ [第38条](../claude-governance-policy.md)（規程の定期レビュー） | モニタリング: 月次・四半期／規程: 6ヶ月ごと／シート棚卸し: 四半期ごと |
| **インシデント対応手順** | [claude-governance-policy.md 第13章 第35–37条](../claude-governance-policy.md) ／ [claude-security-standards.html §7](../claude-security-standards.html) | Critical/High/Medium/Low の分類、対応フロー、規制当局報告（個人情報保護委員会への速報3〜5日／確報30日） |
| **教育・研修** | [claude-governance-policy.md 第30–31条](../claude-governance-policy.md) | 全利用者に年1回のガバナンス研修・15点中7点以上で合格、合格まで付与しない |

---

## 4. 社員以外の協働者（業務委託・派遣等）への適用

外部協働者も対象に含むことを **第2条（適用範囲）** で明示しています：

> [claude-governance-policy.md 第2条](../claude-governance-policy.md)
> 対象者: 当社の役員および従業員（**業務委託先・派遣社員を含む**）で、Claude を業務に使用する全ての者

### 外部協働者にも徹底する運用

1. **同意書の取得（必須）**: 利用開始前に [Responsible Use 同意書](../claude-responsible-use.html) を提出させる
2. **研修の受講（必須）**: ガバナンス研修テスト 7点以上で合格しないとシート付与しない
3. **シートの個別発行**: 共有シートでの利用を禁止し、個人単位で割り当て・剥奪を管理
4. **契約終了時の即時失効**: 契約終了・案件離任のタイミングで SSO / SCIM 連携により自動無効化
5. **アクセス範囲の限定**: ワークスペース／プロジェクト機能で必要最小限のコンテキストのみアクセス可能に

---

## 5. 月次レビュー チェックリスト（運用例）

[claude-governance-policy.md 第32条](../claude-governance-policy.md) を運用に落とすためのチェックリスト例です。Anthropic Console 管理者が毎月実施することを推奨します。

### 利用状況
- [ ] 週次アクティブ利用率を確認（目標: 80%）
- [ ] API トークン消費量を Workspace 別に確認（予算超過がないか）
- [ ] 新規シート付与・剥奪の履歴を確認

### セキュリティ
- [ ] 監査ログ（Audit Log）を確認し、想定外の操作がないか
- [ ] シークレット検出件数（pre-commit hook 等）を確認、0件か
- [ ] プロンプトインジェクション疑い・異常応答の報告有無を確認
- [ ] MCP / 外部アプリ連携の追加申請を確認・承認
- [ ] API Key の有効期限・ローテーション状況を確認

### コンプライアンス
- [ ] 退職者・契約終了者のシート・API Key が剥奪されているか
- [ ] 研修未修了者がシートを保有していないか
- [ ] 顧客契約に関わる利用は [クライアントチェックリスト](../claude-client-checklist.md) を遵守しているか

### インシデント
- [ ] 当月発生したインシデントの一覧と対応状況
- [ ] 再発防止策のフォローアップ状況
- [ ] 経営層・関係部門への共有が必要な事項の確認

---

## 6. 関連ドキュメント

| 種別 | ドキュメント | 内容 |
|---|---|---|
| 規程 | [claude-governance-policy.md](../claude-governance-policy.md) | JDLA 準拠の運用規程全文（14章39条） |
| ガイド | [claude-user-guide.md](../claude-user-guide.md) | 利用者向け：禁止事項・セットアップ・使い方 |
| プライバシー | [claude-data-privacy.md](../claude-data-privacy.md) | データ保持期間・処理場所・学習不使用の詳細 |
| クライアント | [claude-client-checklist.md](../claude-client-checklist.md) | クライアント案件で確認すべき事項・トークスクリプト |
| セキュリティ | [claude-security-standards.html](../claude-security-standards.html) | 入力保護・生成物検証・MCP/Agent 権限・インシデント対応 |
| 同意書 | [claude-responsible-use.html](../claude-responsible-use.html) | 利用開始前に全員が提出するフォーム |

---

> **改訂履歴**
> | 版 | 日付 | 変更内容 |
> |---|---|---|
> | 1.0 | 2026-04-28 | 初版作成（例示項目との対応表として整備） |
