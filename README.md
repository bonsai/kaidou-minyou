# 民謡レーダー（kaidou-minyou）

アプリ名は「民謡レーダー」。近づくと民謡の地がレーダーに映る位置ゲーム。
街道沿いの民謡を集めるデータプロジェクト。位置ゲームの要素を持つ：
スポット（民謡の地）に緯度経度・チェックイン半径・ポイントを持たせ、
街道ルートでスポットをつなぐ。

## 公開（GitHub Pages）

サイト解体（2026-12-03、本人確定「音声とレーダの完全分離 レポもね」）：**Pages の実質は voice-navi（音声）のみ**。レーダーは bonsai/minyo-radar に完全分離した。トップは voice-navi.html へのリダイレクト専用ページに差し替え、GUI ページは公開対象から撤去した（ファイル自体は repo に残し、`_config.yml` の exclude で Pages 公開だけを止めている）。

- トップ（リダイレクト）: https://bonsai.github.io/kaidou-minyou/ → voice-navi.html へ自動転送
- **メイン＝奈良音声「迷っていいとも！」**: https://bonsai.github.io/kaidou-minyou/voice-navi.html ― 公開している唯一の実ページ（奈良音声＝voice-navi＝迷っていいとも！）
- 公開撤去した GUI ページ（repo 内にファイルは残置、Pages では 404）：`app.html`／`cm.html`／`network.html`／`region-map.html`／`wakayama-map.html`／`voice-navi-gui.html`
- **和歌山サブカルレーダー（別 repo）**: https://bonsai.github.io/wakayama-subcul-radar/（bonsai/wakayama-subcul-radar）― 和歌山のサブカルスポット16件をレーダーで見せるページ。和歌山のレーダーは民謡ではなくサブカルで、別 repo に分離した（民謡のレーダーは bonsai/minyo-radar に既にあるため）
- 民謡レーダー（別 repo）: bonsai/minyo-radar ― 民謡のレーダーアプリ本体（全国展開）。レーダーはこちらに完全分離
- 要件: [MRD（市場・利用者要件）](https://github.com/bonsai/kaidou-minyou/issues/9) ／ [PRD（製品要件）](https://github.com/bonsai/kaidou-minyou/issues/10)

## データ

- `data/nara.json` ― 奈良民謡スポット8件＋ルート3本（柳生街道／山の辺の道／吉野路）
- `data/nara.md` ― 同内容の一覧表

座標の精度は `coord_accuracy` で区別する（geocoded＝取得済み／area＝地名レベルの概略・要検証）。

## 音声ナビ「迷っていいとも！」（voice-navi.html）＝奈良音声・サイトのメイン

アプリ名は「迷っていいとも！」（本人の命名、2026-12-03。「笑っていいとも！」のもじりで、迷子を音で助けるアプリの名前）。

呼称の確定（2026-12-03）：この音声ナビのことを「スカウター」と呼ぶ（ボイスナビ＝スカウター、同一のもの）。

コンセプト（本人の言葉、2026-12-03）：レーダーは不要。奈良の街道を歩いて、画面を見ずに、音だけで民謡スポットにたどり着くナビ。

歩きながら使う音声ナビ。**GUI は徹底的に排除した音声UI**：画面にあるのはアプリ名と大きな「ナビ開始」ボタン1つとステータス1行だけで、レーダー表示・スポット一覧・詳細パネルは置かない（旧GUI版は `voice-navi-gui.html` として repo に残してあるが、2026-12-03 のサイト解体で Pages 公開は撤去した）。開始後は画面を見る必要はない。

**情報源は GPS**。`watchPosition` の位置更新がトリガーになり、位置が変わるたびに最寄りスポットと距離を再計算して、節目で自動的に読み上げる（＝GPS が inform してくれる。ユーザーの画面操作は要らない）。

- 開始時：現在地から最寄りスポットの名前・曲名・距離を音声合成で読み上げる。
- 接近：あと約500m／約200mで読み上げる。到着：スポットのチェックイン半径（300〜500m）に入ると曲名を読み上げ＋チャイムし、次のスポットを自動で案内する。
- ピング音：距離が近いほど速く・高く鳴る。方角はステレオの左右で示す（端末の向きが取れれば進行方向基準、取れなければ北基準）。
- 音声コマンド（SpeechRecognition が使える環境のみ）：「つぎ」＝次のスポットへ／「もういちど」＝案内を繰り返す／「とめて」＝終了。使えない環境でもピング音と自動案内だけで成立する。WakeLock は取得可能な場合のみ使う。
- 対象は当面、奈良のみ。奈良の民謡データ（`data/nara.json` の8スポット）を使う。他県のスポットデータ（全36スポット・5県分）は既存資産としてページに埋め込んであるが、プロダクトの対象は当面奈良のみとする。
- 曲の接続は `data/spot-songs.json`（bonsai/zenkoku-seiha の曲をキーで参照）。奈良は8件中7件に曲が接続し、うち5件に音源ファイルがある。
- ページには `data/*.json` のスナップショットを埋め込んでいる（data を更新したらページ側も再生成する）。

### 経緯

もとは bonsai/minyo-radar の独立ページ「スカウター（音のみナビ）」として作られた（2026-12-03 に移植・コンパクトUI化）。同日、本人の方針転換により、街道民謡（この repo）の「音声ナビ」として統合された。minyo-radar 側の scouter.html は残置してある（案内は minyo-radar の README に記載）。

同日さらに、本人の指示で GUI を徹底的に排除した音声UIに作り替えた（現行の `voice-navi.html`）。レーダーや一覧があった GUI 版は `voice-navi-gui.html` として残してある。

同日、本人の確定「音声とレーダの完全分離 レポもね」によりサイトを解体：トップを voice-navi.html へのリダイレクト専用にし、GUI ページ（`app.html`／`cm.html`／`network.html`／`region-map.html`／`wakayama-map.html`／`voice-navi-gui.html`）は `_config.yml` の exclude で Pages 公開から撤去した（ファイルは repo に残置）。Pages の実質は voice-navi（音声）のみとなり、レーダーは bonsai/minyo-radar に完全分離した。

## 予定

- 和歌山の民謡データ（紀伊路・熊野古道）
- 位置ゲーム側の実装（チェックイン、ルート踏破）

## 関連repo（疎結合の連携）

民謡の4repoはコードをimportし合わず、契約とリンクだけでつながる。役割分担と共有契約は [RELATED.md](RELATED.md) を参照（登録簿と契約の正本はハブ neo-minyo-land の docs/repo-map）。

## レーダーアプリの分離（2026-12-01）

レーダーアプリ本体（src/www、app.html、APK化、spec、CM）は **bonsai/minyo-radar** へ分離し、正本はあちらになりました。この repo（kaidou-minyou）は街道・スポットデータの正本として残ります。アプリファイル自体は repo に残してありますが、2026-12-03 のサイト解体でこちらの Pages 公開は voice-navi（音声）のみに絞りました（「音声とレーダの完全分離」）。

役割分担として、民謡レーダー（bonsai/minyo-radar）は全国展開のアプリとして別に進み、街道民謡（この repo）は街道データと奈良の音声ナビ「迷っていいとも！」の側を担います。
