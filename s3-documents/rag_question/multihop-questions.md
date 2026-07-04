# マルチホップ検索 質問例

Bedrock Managed Knowledge Base の Agentic Retrieval 検証用サンプルクエリ集。  
各質問は複数文書をまたいで回答を構成する必要があります。

---

## 2ホップ質問

### Q1. 解約後のデータはいつ物理削除されますか？

**期待する回答の構成:**
- FAQ（Q5）→ 解約後30日でエクスポート期限
- security-policy → 30日経過後にゼロ上書き×3回で物理削除、バックアップは最大90日以内に削除

**参照文書:** `shanai-faq.md` → `security-policy.md`

---

### Q2. 監査ログは何日間保存されますか？また、暗号化はどのように行われますか？

**期待する回答の構成:**
- seihin-shiyo → 監査ログ保持期間 365日、イミュータブルストレージ保存
- security-policy → AWS KMS（AWSマネージドキー）でAES-256暗号化

**参照文書:** `seihin-shiyo.md` → `security-policy.md`

---

### Q3. トライアル期間中のデータ保持期間を教えてください。また、解約時の削除フローも知りたいです。

**期待する回答の構成:**
- seihin-shiyo → トライアル中は14日（変更不可）
- security-policy → 解約後30日でエクスポート可能、その後物理削除

**参照文書:** `seihin-shiyo.md` → `security-policy.md`

---

## 3ホップ質問

### Q4. フランクフルトリージョンでGDPRに対応しているとのことですが、保存データの暗号化方式と鍵管理の方法を教えてください。

**期待する回答の構成:**
- FAQ（Q3）→ リージョン詳細は製品仕様書を参照
- seihin-shiyo → フランクフルト（eu-central-1）でGDPRデータ居住地オプションあり
- security-policy → AES-256 + AWS KMS CMK、SOC2/ISO27001取得済み、GDPR準拠

**参照文書:** `shanai-faq.md` → `seihin-shiyo.md` → `security-policy.md`

---

### Q5. APIレート制限を超えた場合の動作、通信の暗号化方式、および各プランの料金を教えてください。

**期待する回答の構成:**
- FAQ（Q10）→ HTTP 429 + Retry-Afterヘッダー、詳細は製品仕様書へ
- seihin-shiyo → プラン別レート制限値（Starter: 60/分、Business: 300/分、Enterprise: 1,000/分）
- seihin-shiyo → プラン料金（Starter: ¥9,800、Business: ¥29,800、Enterprise: 要見積）
- security-policy → TLS 1.2以上必須、推奨TLS 1.3

**参照文書:** `shanai-faq.md` → `seihin-shiyo.md` → `security-policy.md`

---

### Q6. セキュリティ監査ログはどこのリージョンで利用でき、どれくらい保持され、暗号化はどうなっていますか？

**期待する回答の構成:**
- FAQ（Q7）→ 保持期間の詳細は製品仕様書を参照
- seihin-shiyo → 監査ログ365日保持、対応リージョン一覧
- security-policy → AES-256 + AWS KMS、ISO27001取得済み

**参照文書:** `shanai-faq.md` → `seihin-shiyo.md` → `security-policy.md`

---

## 検証のヒント

- **通常Retrieve** と **Agentic Retrieval** で同じ質問を投げて回答品質・レイテンシを比較する
- Agentic Retrieval は1コールで複数文書を横断するが、内部的に約2回のRetrieve相当の処理が走る
- 回答に引用元文書名が含まれているか（グラウンディング）を確認する
- 2ホップ質問で精度を確認してから3ホップ質問へ進む順序が推奨
