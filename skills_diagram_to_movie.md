# Diagram Animate
https://skillmd.com/skills/paldom/diagram-animate

```
npx get-skill add paldom/diagram-animate
```

共有いただいた `diagram-animate.zip` は、**構成図やフロー図をアニメーション（GIFや動画、HTMLなど）に変換するためのAIエージェント用スキル** です。

アーカイブ内には `SKILL.md` のほか、アニメーション生成やキャプチャ用のスクリプトが含まれています。

### 含まれている主なファイル構成

* **スキル定義・評価データ**
* `SKILL.md`: AIエージェントに読み込ませるスキルの手順書・ルール定義
* `evals/evals.json`: スキルの動作テスト・評価用データ


* **実行スクリプト**
* `scripts/animate.py`: 図のアニメーション処理を行うメインスクリプト（約43KBと最もボリュームがあります）
* `scripts/design_tokens.py`: 色・フォント・余白などのデザイントークン定義
* `scripts/deck.py`: プレゼン資料（スライドデッキ）向けの出力・制御スクリプト
* `scripts/capture.mjs`: Node.js製の画面キャプチャ用スクリプト（ブラウザ上でアニメーションをレンダリングして画像や動画に書き出す用途と推測されます）


* **依存関係管理**
* `assets/package.json` / `assets/package-lock.json`: `capture.mjs` などを動かすためのNode.jsパッケージ定義





### どんな仕組みか

構成から見ると、**Python (`animate.py` / `design_tokens.py` / `deck.py`) で図やスライドのアニメーションデータ（おそらくHTML/SVGなど）を生成し、Node.js (`capture.mjs`) でキャプチャしてアニメーション画像や動画に仕上げる**、という流れのツールです。

※現在確認できているのはZIP内のファイル一覧（メタデータ）のみのため、具体的なコマンドや対応フォーマットの詳細が知りたい場合は、`SKILL.md` の中身をそのまま貼り付けていただければさらに詳しく解説できます。






# svg-to-video
https://github.com/GehDoc/svg-to-video

構成図やプレゼン用の図を、AIに「動きをつけて作ってもらいたい」場合
→ diagram-animate が向いています。design_tokens.py や deck.py が入っているため、スライドデッキに馴染む見た目で図を動かす用途に特化していると考えられます。   手元にあるアニメーションSVGやLottie素材を、透過MOVや高品質なGIF・MP4・WebPなどに「変換・エンコードしたい」場合
→ svg-to-video が向いています。フォーマットごとの変換エンジンやメタデータ制御、透過処理、FFmpeg連携まで作り込まれており、単なるAIスキルだけでなくWebアプリやMCPサーバーとしても動かせます。   
