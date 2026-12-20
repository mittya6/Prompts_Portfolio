# デザイン関連 AIエージェントスキルまとめ

AIコーディングエージェント（Claude Code, Codex, Cursor など）で高品質なUI/UX・デザインを構築するためのスキル・リポジトリの個人用まとめです。

---

## 目次

- [総合デザイン・UI品質向上](#総合デザインui品質向上)
- [アニメーション・インタラクション・デザインエンジニアリング](#アニメーションインタラクションデザインエンジニアリング)
- [デザインシステム・DESIGN.md](#デザインシステムdesignmd)
- [図解・ダイアグラム](#図解ダイアグラム)

---

## 総合デザイン・UI品質向上

### [Impeccable](https://impeccable.style/)

AIエージェントに不足しがちな「デザインの語彙」と基準を提供する包括的なデザインスキル。初期アイデアからPRマージまで、既存のデザインシステムを尊重しながら「AIっぽさ（AI slop）」を自動検出・排除します。

- **主な特徴:**
  - 63項目の自動チェックによるAI特有のありきたりなUIの検出・除去
  - `/polish`, `/distill`, `/typeset`, `/audit` など、目的別のコマンドが豊富
  - プロジェクトの意図を保存する `PRODUCT.md` や `DESIGN.md` の生成・読み込みに対応
  - 実行中のアプリをブラウザで確認しながら要素単位で調整できる Live Mode を搭載
- **インストール / 初期化:**
  ```bash
  npx impeccable install
  /impeccable init
  ```

---

### [Taste Skill](https://www.tasteskill.dev/)

汎用的なレイアウトを避けるためのデザインリファレンス、画像アセット、ルールをエージェントに与えるオープンソーススキル。生成結果を実際のブラウザ（デスクトップ・タブレット・モバイル幅）で視覚的に自己チェックします。

- **主な特徴:**
  - 余白のズレ、テキストの切れ、画像不足などを複数画面幅で自動検証・修正
  - ライセンスフリーの画像（Wikimedia Commons等）の検索・配置や画像生成に対応
  - ダッシュボードやグラフ、テーブルをユースケースに合わせて構築可能
  - 要件: Node 22+ および Chrome / Edge / Chromium
- **インストール:**
  ```bash
  npx skills add Leonxlnx/taste-skill
  ```

---

### [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

複数のプラットフォーム・フレームワークでプロフェッショナルなUI/UXを構築するためのデザインインテリジェンスを提供するスキル。v2.0では要件から数秒で完全なデザインシステムを生成する推論エンジンを搭載しています。

- **主な特徴:**
  - 194業種向けの推論ルール、80種のUIスタイル、194のカラーパレット、74のフォント組み合わせを内蔵
  - 業界ごとのアンチパターン除外や納品前チェックリスト（コントラスト比、レスポンシブ、フォーカス状態等）を自動出力
  - SaaS、Fintech、ヘルスケア、ECなど幅広いドメインに対応
- **リポジトリ:** `nextlevelbuilder/ui-ux-pro-max-skill`

---

### [Hallmark](https://www.usehallmark.com/)

コーディングエージェント向けに「デザインのセンス（Taste）」を提供するスキル。「AI slop」をなくすため、コーディング前に設計を行い、実際のブラウザでのLinter（`sloplint`）チェックとレビューを実行します。

- **主な特徴:**
  - Editorial / Modern minimal / Atmospheric / Playful など50種類のテーマを収録（カスタムデザインも可能）
  - ビルドごとにレイアウト構成やセクション順序をゼロから設計
  - 既存サイトのリデザイン（`/hallmark redesign <path>`）や、`design.md` の読み込みにも対応
  - APIキー不要でオープンライセンスの写真ライブラリを利用可能
- **インストール:**
  ```bash
  npx skills add nutlope/hallmark -g
  ```

---

### [refactoring-ui-skill](https://github.com/LovroPodobnik/refactoring-ui-skill)

名著『Refactoring UI』（Adam Wathan & Steve Schoger著）の実践的なデザイン原則を、Claude Code向けのルールとスラッシュコマンドに落とし込んだスキル。

- **主な特徴:**
  - 定義済みのスペーシングスケール（4, 8, 12, 16, 24, 32, 48, 64px）やタイプスケール（12〜36px）を強制
  - HSLカラーによる適切な彩度・色相設計、ウェイトと色による視覚的階層、エレベーション（影）のルールを定義
  - `/ui-refactor`, `/fix-hierarchy`, `/fix-typography`, `/fix-layout`, `/fix-colors` などのコマンドを提供
- **導入方法:** リポジトリ内の `.claude` フォルダをプロジェクトルートにコピー

---

## アニメーション・インタラクション・デザインエンジニアリング

### [emilkowalski / skills](https://github.com/emilkowalski/skills)

VercelやLinearでの経験を持つEmil Kowalski氏による、デザイナー・エンジニア向けのUI＆アニメーションスキル集。AIが選びがちな不自然なイージングやボーダーなどを防ぎ、細部のクオリティを引き上げます。

- **主な特徴:**
  - **アニメーション系:** `animate`, `animate-expo`, `review-animations`, `improve-animations`, `remove-animations`, `choreograph`, `animation-performance`, `interrupt-ui` など
  - **UI設計・検証系:** `apple-design`（WWDCの原則をWeb向けに翻訳）, `gestures`, `mobile-native`, `break-ui`（最悪ケースのデータでUIをテスト）, `fix-layout-shift`, `ui-research`
  - **学習系:** セッション末尾にデザイン修正内容を `DESIGN.md` にルール化する `learn-taste`
- **インストール:**
  ```bash
  npx skills@latest add emilkowalski/skills
  ```

---

## デザインシステム・DESIGN.md

### [interface-design](https://github.com/Dammyjay93/interface-design)

ダッシュボード、アプリ、管理画面などのプロダクトUIに特化したデザインエンジニアリングスキル（マーケティングサイト向けではない）。セッションをまたいでデザイン決定を記憶・維持します。

- **主な特徴:**
  - 余白・色・階層・サーフェスなどの決定を `.interface-design/system.md` に保存し、次回以降のセッションで自動的に適用
  - Precision & Density、Warmth & Approachability などプロジェクトの文脈に応じたデザインの方向性を提案
  - `design-review`（厳格な階層・クラフトレビュー）や `design-deslop`（生成UI特有の雑さを除去）のパスを備える
- **インストール:**
  ```bash
  npx skills add https://github.com/dammyjay93/interface-design --skill interface-design
  ```

---

### [awesome-design-md](https://github.com/voltagent/awesome-design-md)

人気ブランドやサービスのデザインシステムを解析し、AIエージェントがそのまま読み込めるプレーンテキストの `DESIGN.md` ファイルとしてまとめたコレクション。

- **主な特徴:**
  - プロジェクトルートに `DESIGN.md` を配置するだけで、そのブランドらしい世界観・トークン・ルールに沿ったUIをエージェントが生成可能
  - AI/LLM（Anthropic, OpenAI, Claude, Perplexity等）、開発ツール（Linear, Vercel, Cursor, Stripe, Supabase等）、SaaS（Notion, Figma, Framer等）など多数の実例を収録
  - `AGENTS.md`（構築方法）と対になる、`DESIGN.md`（見た目と手触り）のテンプレートとして活用可能
- **リポジトリ:** `voltagent/awesome-design-md`

---

## 図解・ダイアグラム

### [diagram-design](https://github.com/cathrynlavery/diagram-design)

Mermaidのありきたりな見た目や不自然な影を排除し、エディトリアル品質の図解を単一のHTML＋SVGファイルとして生成するエージェントスキル。

- **主な特徴:**
  - アーキテクチャ図、シーケンス図、象限チャートなど54種類のダイアグラムに対応
  - 対象サイトのURLを指定することでパレットやフォントを読み込み、自社ブランドに合わせた図解を作成可能
  - 外部依存なしで開ける1つの `.html` ファイルとして出力（Mermaid / PlantUML / Excalidrawからのインポートにも対応）
- **インストール:**
  ```bash
  npx skills add cathrynlavery/diagram-design
  ```