# こえへんマスター

3秒録音して、声を変えて遊べるブラウザアプリです。

**▶ 使ってみる： https://kurimob-cmd.github.io/VoiceChanger/**

## できること

- マイクで3秒だけ録音（自動で止まります）
- フィルタ10種：ノーマル／ロボット／宇宙人／リス／悪魔／電話／ラジオ／エコー／逆再生／水中
- タップするたびに、そのフィルタで再生
- 声リンクを共有：録音した声そのものをURLの中に入れてコピー／Xで共有できます（声専用の圧縮で3秒が約700文字に収まります）。リンクを開いた人は、その声が自動再生されます（ブラウザが音を止めた場合は最初のタップで再生）
- フィルタのリンクを共有（`?f=robot` のようにURLでフィルタを指定できます。開いた人は同じフィルタで録れます）
- マイクが使えない環境向けに、音声ファイルを選んでフィルタをかけることもできます
- マイクがなくても、サンプル音声で試せます
- 日本語／英語切り替え

## プライバシー

録音した音声は、端末の中だけで処理されます。サーバーに送られることはありません。

ブラウザだけ・登録不要・無料です。

## 技術

単一の `index.html` のみ。Web Audio API（フィルタ）と MediaRecorder（録音）を使っています。声リンクはLPCボコーダで声を圧縮してURLパラメータに埋め込む仕組みです。

## 作者の他のアプリ

- [かんじマスター](https://kurimob-cmd.github.io/KanjiMaster/) — 忘却曲線で復習する漢字ゲーム
- [けいさんマスター](https://kurimob-cmd.github.io/CalcMaster/) — 計算ゲーム
- [医療費台帳](https://kurimob-cmd.github.io/MedicalExpenseLedger/) — 医療費控除の集計
- [フリマ台帳](https://kurimob-cmd.github.io/FleaMarketLedger/) — フリマの利益計算
- [ポケットペット](https://kurimob-cmd.github.io/PocketPet/) — QRコードで交流・交配できる育成ペット
- [料理の工程タイマー](https://kurimob-cmd.github.io/Timer/) — 工程ごとの火加減メモとタイマー

note： https://note.com/lucid_heron654 ／ Zenn： https://zenn.dev/kuri_cmd ／ X： https://x.com/NipponTimePrtcl
- 新しいバージョンが出たら、ページ下部に更新通知が表示されます。「更新する」を押すと最新版に切り替わります。
