# 関連リポジトリ

このリポジトリの責務は、街道・民謡スポットデータの正本と、奈良の音声ナビ「迷っていいとも！」です。

| リポジトリ | 責務 |
|---|---|
| [kaidou-minyou](https://github.com/bonsai/kaidou-minyou) | 街道・民謡スポットデータ、奈良の音声ナビ |
| [minyo-radar](https://github.com/bonsai/minyo-radar) | 民謡レーダー、位置ゲーム、GUI、APK |
| [neo-minyo-land](https://github.com/bonsai/neo-minyo-land) | 全体ハブ、repo-map、共有契約 |
| [zenkoku-seiha](https://github.com/bonsai/zenkoku-seiha) | 民謡の曲・音源・振付ボーンデータ |
| [min-yoh-abc](https://github.com/bonsai/min-yoh-abc) | ZINE・出版物・教材 |

## 共有ルール

- コードは相互 import しない。サブモジュール化もしない。
- スポットID・曲ID・県キーを契約に従って参照する。
- スポットデータの正本は本リポジトリの `data/<県スラッグ>.json`。
- 曲・音源の正本は `zenkoku-seiha`。
- リポジトリ登録簿と共有契約の正本は `neo-minyo-land/docs/repo-map`。
