# Voronoi Diagram Generator

- **スラグ**: voronoi-diagram-gen
- **カテゴリ**: E:visual
- **配分バケット**: visual
- **スコア**: F=9 N=7 V=7 FUN=8 R=1 / 総合=8.4

## 機能要旨

400x400 Canvas に 10/30/50/100 個切替可能な点群を散布し、各ピクセルが最も近い点の色で塗られるブルートフォース最近傍ボロノイ図を描画。色相モード rainbow / grayscale / sunset の 3 種、点マーカー表示トグル、Ctrl+Enter で再生成のショートカット対応。

## 使い方

1. 点の数（10/30/50/100）と色相モードを選択
2. 「生成する」ボタンまたは Ctrl+Enter で再計算
3. 「点を表示」チェックでセル中心マーカー ON/OFF
4. 設定は自動的に localStorage に保存され、再訪時に復元

## localStorage キー一覧

- `voronoi-diagram-gen:lastSettings` — `{pointCount, colorMode, showPoints}` の最終設定

## ビジュアル要件 (v1.2)

- zinc-900 ベース + violet-900/fuchsia-950 ラジアルグラデ
- 生成ボタンに pulse-glow アニメ
- Canvas 描画後に fade-in（scale+opacity）

## アクセシビリティ最低限 (v1.2)

- 全 select / button / checkbox / canvas に `aria-label`
- `aria-live="polite"` ステータス表示
- Toast `role="status"`
- Ctrl+Enter で生成、Tab で全要素到達可

## 外部依存

- Tailwind CDN のみ
- 外部 API なし（Canvas 2D / Math.random のみ）

## 起動方法

`index.html` をブラウザで開く。
