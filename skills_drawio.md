
# drawio-skill
https://github.com/Agents365-ai/drawio-skill


`Agents365-ai/drawio-skill` は、自然言語や実際のソースコード・インフラ構成などから、編集可能な draw.io（`.drawio`）のアーキテクチャ図を自動生成・同期・テストできる AI エージェント用スキル（CLI / MCP サーバー付き）です。

Claude Code、Cursor、GitHub Copilot、Codex などの Agent Skills に対応したツールに組み込んで使います。

### 主にできること

* **自然言語・画像からの図生成**
* 文章で指示するだけで `.drawio` の XML を作成し、画像出力して重なりや文字切れを AI がセルフチェックして自動修正してくれます。
* ホワイトボードの写真やスクリーンショットを読み込ませ、元のレイアウトを保ったまま編集可能な `.drawio` に変換（脱ラスタライズ）できます。
* Mermaid 形式（マインドマップ、ガントチャート、カンバンなど28種類）からネイティブな `.drawio` への変換にも対応しています。


* **実際のソース・構成からの自動生成**
* **コードベース:** Python / JS-TS / Go / Rust の import グラフやクラス階層を可視化。
* **IaC / インフラ:** Terraform、Kubernetes、`docker-compose` や、`terraform show -json` / `kubectl get -o json` などの実環境スナップショットから AWS / Azure / GCP / K8s の公式アイコン付きの図を作成。
* **スキーマ / CI:** SQL DDL（ER図）、OpenAPI / Swagger、AsyncAPI、Protobuf、GraphQL、GitHub Actions / GitLab CI のパイプラインを図解。


* **図の維持・同期・テスト（Diagram-as-Test）**
* **差分同期:** コードや構成が変わっても、手動で微調整したレイアウト（座標や装飾）を壊さずに変更点だけを同期できます。
* **アーキテクチャテスト:** 「インターネットからDBへの直接アクセス禁止」「循環依存のチェック」などのルールを YAML/JSON で定義し、CI（GitHub Actions）で PR ごとに検証・視覚的な差分表示ができます。
* **分析・シミュレーション:** 依存関係のクエリや、特定コンポーネントが落ちた際の影響（障害伝播）のシミュレーション機能も備えています。


* **共有・エクスポート・見た目の調整**
* 1コマンドでインタラクティブな HTML ビューア（ズーム・検索対応）、PowerPoint（スライド画像）、アニメーション付き SVG、Mermaid / Markdown 形式に出力できます。
* ダークモードなどのスタイル変更、レイアウトを崩さない多言語ラベルへの切り替え、10,000以上の公式アイコンや 321種の AI/LLM ロゴの利用が可能です。



### 導入方法の概要

利用するには、ローカル環境に **draw.io デスクトップアプリの CLI（バージョン 30 以上を推奨）** をインストールした上で、以下のコマンドなどでスキルを追加します。

```bash
npx skills add Agents365-ai/drawio-skill -g

```

なお、コア機能はオフライン・標準ライブラリ中心で動作し、MCP サーバーとして Claude Desktop や VS Code などから呼び出すこともできます。