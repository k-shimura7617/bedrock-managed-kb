# Amazon Bedrock Managed Knowledge Base — 調査メモ

> 調査日: 2026-06-27  
> GA日: 2026-06-17 (AWS Summit New York 2026)

---

## 通常KB (Customer-managed) との違い

| 項目 | Customer-managed KB | Managed KB |
|------|--------------------|-----------:|
| ベクターストア | 自前管理（OpenSearch Serverless / Aurora / Neptune Analytics） | AWS完全管理・自動スケーリング |
| データコネクタ | S3のみ | S3 + 5種（計6種） |
| ACL（文書レベル権限） | 非対応 | 対応（Web Crawler除く） |
| AgentCore Gateway連携 | 手動統合 | ネイティブ対応 |
| Smart Parsing | 手動設定 | 自動 |
| Agentic Retrieval | 非対応 | 対応 |
| マルチモーダル | 限定的 | テキスト/画像/音声/動画/多言語 |

---

## 主要機能

### 1. データコネクタ（6種）

- Amazon S3
- SharePoint
- Confluence
- Google Drive
- OneDrive
- Web Crawler

自動同期付き。Web Crawler以外はACL（ドキュメントレベルの権限フィルタリング）が使える。

### 2. Smart Parsing

- データタイプ・コネクタごとに最適なパース戦略を**自動選択**
- テーブル・図版を含む文書には Bedrock Data Automation を自動適用（ページ単位課金）
- メタデータ・埋め込み画像・スレッドコンテキストを保持
- デフォルトパーサーは無料

### 3. Agentic Retrieval

- 複雑なマルチホップクエリを自動オーケストレーション
  1. クエリ計画
  2. 中間レスポンス評価
  3. 再ランキング
- 複数KBをまたいだ検索も可能
- コスト: 1 Agentic Retrieve APIコール ≒ 通常Retrieve × 約2回分

### 4. AgentCore Gateway / MCP連携

- Managed KBをそのまま **MCPツールとして公開** できる（ゼロコード）
- 対応フレームワーク: CrewAI / LangGraph / LlamaIndex / Strands Agents など任意
- 自動権限管理・組み込みオブザーバビリティ付き
- 管理者がパラメータ公開範囲をコントロール可能

---

## 料金モデル

| 課金対象 | 内容 |
|----------|------|
| 保存データ量 | インデックス済みデータのサイズ |
| Retrieve APIコール数 | オンデマンド従量課金 |
| Bedrock Data Automation | ページ単位課金（Smart Parsing使用時） |

前払い不要・コミットメント不要。

---

## 対応リージョン

- us-east-1 (N. Virginia)
- us-west-2 (Oregon)
- ap-southeast-2 (Sydney)
- ap-northeast-1 (Tokyo)
- eu-west-1 (Dublin)
- eu-central-1 (Frankfurt)
- eu-west-2 (London)
- GovCloud (US-West)

---

## ハンズオン注目ポイント

1. **コネクタ設定とACL** — SharePoint/Google Drive連携時のOAuth設定フロー
2. **Smart Parsing の挙動差** — PDFやスキャン画像入りS3バケットで精度差が出やすい
3. **Agentic Retrieval vs 通常Retrieve** — レイテンシとコストのトレードオフ確認
4. **AgentCore Gateway経由のMCP公開** — MCPツール化の手順とパラメータ制御

---

## 参考リンク

- [GA発表 (What's New)](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-managed-knowledge-base/)
- [AWS Blog: Introducing Managed Knowledge Base](https://aws.amazon.com/blogs/aws/introducing-amazon-bedrock-managed-knowledge-base-for-faster-more-accurate-enterprise-ai-applications/)
- [DevelopersIO: GA記事](https://dev.classmethod.jp/en/articles/20260617-amazon-bedrock-managed-knowledge-base/)
- [AWS Docs: Build a managed knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-build-managed.html)
- [AWS Docs: AgentCore Gateway連携](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-gateway-target.html)
- [Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
