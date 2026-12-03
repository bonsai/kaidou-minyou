# 街道民謡データと音声ナビ

このリポジトリは、街道・民謡スポットのデータ正本と、奈良の音声ナビ「迷っていいとも！」を管理します。

## 公開

- [迷っていいとも！](https://bonsai.github.io/kaidou-minyou/voice-navi.html)
- トップページは音声ナビへ転送します。

## データ

- `data/<県スラッグ>.json` — 民謡スポットと街道ルートの正本
- `data/<県スラッグ>.md` — 人が確認するための一覧
- `data/spot-songs.json` — スポットと曲データの参照関係
- 座標精度は `coord_accuracy`（`geocoded` / `area`）で管理します。

スポットデータを更新した場合は、音声ナビ内に埋め込まれたデータスナップショットも更新してください。

## 音声ナビ

「迷っていいとも！」は奈良の街道を歩きながら、画面を見ずに音だけで民謡スポットへ向かうナビです。GPSの位置更新をもとに、最寄りスポット・接近・到着を音声とピング音で案内します。

## リポジトリの役割分担

- `kaidou-minyou` — スポット・街道データの正本、奈良の音声ナビ
- [`minyo-radar`](https://github.com/bonsai/minyo-radar) — 民謡レーダー本体、位置ゲーム、GUI、APK
- [`neo-minyo-land`](https://github.com/bonsai/neo-minyo-land) — 全体ハブとリポジトリ間の共有契約

コードを相互 import せず、ID・データ形式・リンクによって疎結合で連携します。詳細は [RELATED.md](RELATED.md) を参照してください。
