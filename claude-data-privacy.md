# Claude データプライバシーポリシー

社内での Claude（Anthropic 社）利用における、入力データ・会話・添付ファイルの取り扱い方針をまとめています。

---

## 目次

1. [プラン別のデータ保護レベル](#プラン別のデータ保護レベル)
2. [送信されるデータの種類](#送信されるデータの種類)
3. [データの保持期間](#データの保持期間)
4. [データの処理場所](#データの処理場所)
5. [学習への不使用について](#学習への不使用について)
6. [入力してはいけない情報](#入力してはいけない情報)
7. [管理者によるポリシー制御](#管理者によるポリシー制御)
8. [参考リンク](#参考リンク)

---

## プラン別のデータ保護レベル

| 項目 | Free / Pro / Max | Team（社内利用） | Enterprise / 商用 API |
|---|:---:|:---:|:---:|
| 入力・会話の学習利用 | 設定により変動 | **なし** | **なし** |
| 組織単位のポリシー管理 | ❌ | ✅ | ✅ |
| SSO / SCIM | ❌ | △（SSO のみ） | ✅ |
| 監査ログ | ❌ | △ | ✅ |
| データ保持期間のカスタム | ❌ | ❌ | ✅ |
| Zero Data Retention（ZDR） | ❌ | ❌ | ✅（要契約） |
| データ処理リージョン選択 | ❌ | ❌ | △（AWS Bedrock / GCP Vertex 経由） |

> **社内では Team / Enterprise または組織契約 API を使用しているため、入力データは学習に使用されません。**

---

## 送信されるデータの種類

Claude が応答を生成する際、以下のデータが Anthropic のサーバーに送信されます。

### Claude.ai / Desktop 利用時
- 入力したテキスト・会話履歴
- アップロードした添付ファイル（PDF、画像、Excel、コード等）
- Project に登録した指示・参照ファイル
- 選択中のツール（MCP / 外部アプリ連携）経由で渡すデータ

### Claude Code 利用時
- 対話プロンプト
- Claude が読むと判断したファイル内容（`permissions` 設定に従う）
- 実行結果・ターミナル出力（Claude に戻す範囲）
- Git 情報（ブランチ名・diff 等）

### Claude API 利用時
- プロンプト（System / User / Assistant）
- Tool Use（function calling）の入出力
- 添付ファイル・画像
- キャッシュキー（プロンプトキャッシング利用時）

---

## データの保持期間

| データ種別 | 保持期間 |
|---|---|
| Claude API プロンプト・応答 | 原則 **30 日以内**（ZDR 契約時は即時破棄） |
| Claude.ai の会話履歴 | ユーザー削除まで保持（Enterprise はカスタム設定可） |
| 添付ファイル | 会話に紐づき保存 |
| Trust & Safety（違反検知）目的 | 最大 **2 年**（学習には使用しない） |
| 利用メトリクス・課金データ | 規約に基づく期間 |
| 監査ログ（Enterprise） | 管理者設定による（SIEM 連携可） |

---

## データの処理場所

- データ処理は **Anthropic のサーバー（主に米国）** で行われます
- Enterprise では AWS Bedrock・GCP Vertex AI 経由で利用することにより、特定リージョン（EU・日本等）での処理を選択できます
- Team および標準 API ではリージョン選択はできません
- 社内の情報セキュリティ方針に基づき、機密性の高いデータの入力には注意してください

---

## 学習への不使用について

Team / Enterprise / 商用 API（Anthropic Commercial Terms 適用）では、Anthropic の商用規約により以下が保証されています。

- 入力・出力データは **Anthropic のモデル学習に使用されない**
- 他の組織・ユーザーへの応答にあなたのデータが使用されない

ただし、以下の点には注意が必要です。

- 上記はあくまで契約上の保証であり、**技術的に送信自体が行われないわけではありません**
- 通信はインターネット経由で行われるため、機密情報は入力しないことを推奨します
- 個人プラン（Free / Pro / Max）ではモデル改善への利用がオプトアウト方式になっている場合があり、業務利用は禁止です

---

## 入力してはいけない情報

以下の情報は Claude.ai・Claude Code・Claude API を問わず **絶対に入力しないでください**。

```
❌ 禁止
- API キー・アクセストークン・パスワード・秘密鍵
- 個人情報（氏名・メールアドレス・電話番号・マイナンバーなど）
- 顧客・取引先の機密情報
- 社外秘の独自アルゴリズム・設計情報
- 契約書・法的文書の本文
- 未公開の財務情報
- 要配慮個人情報（病歴・犯罪歴・信条・人種等）
```

万が一入力してしまった場合は、該当のシークレット・トークンを即座にローテーションし、[セキュリティチームに報告](claude-security-standards.html)してください。

---

## 管理者によるポリシー制御

Anthropic Console の管理者は以下の設定を行うことができます。

### 利用可能な制御項目

| 設定 | 内容 |
|---|---|
| メンバー管理 | シートの割り当て・剥奪、SSO 連携、SCIM 自動プロビジョニング |
| ワークスペース／プロジェクト分離 | 機密性別にアクセス範囲を分離 |
| MCP / 外部アプリ承認 | 接続可能な外部サービスを限定 |
| データ保持期間 | Enterprise ではカスタム保持期間を設定可能 |
| ZDR（Zero Data Retention） | 営業窓口を通じて申請 |
| 監査ログ / SIEM 連携 | Enterprise で利用可能 |

### 設定場所

```
Anthropic Console (console.anthropic.com)
→ Settings → Members / Workspaces / Policies
```

管理者設定の変更が必要な場合は [管理者へ問い合わせ](support-email.html) ください。

---

## 参考リンク

- [Anthropic Trust Center](https://trust.anthropic.com/)
- [Anthropic Privacy Policy](https://www.anthropic.com/legal/privacy)
- [Anthropic Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms)
- [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)
- [社内セキュリティ基準](claude-security-standards.html)
- [Claude ページへ戻る](claude.html)
