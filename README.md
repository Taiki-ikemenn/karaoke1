# karaoke1

本物のカラオケ機器風の Web カラオケ。`index.html` 1枚で、本体・リモコン・マイク端末の3役を兼ねます（GitHub Pages 想定）。

## 使い方

| 役 | URL | 説明 |
|---|---|---|
| 本体（テレビ側） | `…/karaoke1/!`（全角「！」・半角 `!` どちらも可） | 画面を映す端末。最初に「スタート」を1回押す |
| リモコン | `…/karaoke1/` | 本体の接続番号を入れて予約・操作・設定・曲登録 |
| マイク端末 | `…/karaoke1/?mic` | 本体の接続番号を入れてマイクONにすると声が本体に入る（リモコンの「操作」タブからも可） |

- 接続番号は本体の「接続番号を変更」で変更でき、各端末に保存されます。
- `404.html` が、GitHub Pages で 404 になる `…/!` を `index.html#!` に転送します。

## Firebase（たいアカウント tai-account を使用）

`index.html` 冒頭の `FIREBASE_CONFIG` に tai-account の設定を入れてあります。データは `karaoke_rooms` / `karaoke_songs` に保存され、他のアプリのデータとは混ざりません。下のルールは、**今のルールを消さずに追加**してください。

## Firebase の準備（予約・マイク接続・曲共有）

1. Firebase でプロジェクトを作り、Firestore を有効化（Storage・Realtime Database は使いません）。
2. 最初の画面に `firebaseConfig` を貼り付ける（各端末に保存）。`index.html` 冒頭の `FIREBASE_CONFIG` に直接書いてもOK。
3. Firestore ルール例（家庭内利用向けの簡易版。公開運用する場合は絞ってください）:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /karaoke_rooms/{room=**} { allow read, write: if true; }
    match /karaoke_songs/{song} { allow read, write: if true; }
    match /karaoke_files/{f=**} { allow read, write: if true; }
  }
}
```

4. アップロードしたファイル（音源・MV）は Storage ではなく、分割して Firestore の `karaoke_files` に保存されます（1ファイル30MBまで。無料枠の書き込み・読み取り回数に注意）。

「ローカルで試す」を選ぶと Firebase なしで、同じブラウザ内のタブ同士だけで動作確認できます。

## 曲の登録（リモコン →「曲登録」）

- 曲番号・曲名・歌手
- 音源: ファイル（mp3・mp4など。アップロード or URL）／ YouTube（音声もYouTube。音量は100%まで）
- MV: YouTube または動画ファイル（任意）。音声は「音源」か「MV動画」のどちらを使うか選べます
- 歌詞: LRC 形式。**LRCLIB**（無料）で検索して取り込めます
- 音程: ボーカルのみ音源から自動生成、または簡易エディタで手入力。無い曲はリズム・安定性・表現力のみで採点
- 同梱の「デモソング」（番号 000001）は、オケも歌詞も音程も内蔵した動作確認用です

音源・歌詞は権利者の許諾の範囲でご利用ください。

## 採点

音程50 / リズム20 / 安定性15 / 表現力15（ビブラート・しゃくり・抑揚）。男女でオクターブがズレても減点しません。
採点は **エコーをかける前の生の声** で行います。

## エコーとキンキン対策

- マイク: ローカット(90Hz) → 高域シェルフ(-4dB/6kHz) → コンプレッサー → 音量
- エコー: プリディレイ40ms → 暗めの残響 → 3kHz以上カット／250Hz以下カット → 少なめ(約12%)
- 最終段リミッター（音量150%でも割れない）
- マイク取り込みは echoCancellation ON / noiseSuppression OFF / autoGainControl OFF
- 本体マイクの声はテレビから出さない設定が初期値（ハウリング防止）

## 未対応

- キー（音程）変更・テンポ変更
- 複数台のマイク同時接続（最後に接続した1台が有効）

## バージョン / バックアップ

- 現在 v1.1.0。本体の左下とリモコン上部に表示されます。
- リモコン「曲を選ぶ」→「データ」で、曲データ（歌詞・音程・設定）をJSONに書き出し／復元できます。音源・MVファイルを含める書き出しも選べます。
