# 焚き火の会 FIREPARTY サイト

焚き火の会 FIREPARTY の告知サイト。参考にした雰囲気は B.LEAGUE仕事図鑑（流れる写真の壁・縦のハッシュタグ・大きな英字見出し）。

## 中身

- `index.html` … サイト本体（HTML・CSS・JS を1ファイルにまとめている）
- `media/` … 炎の動画ループ、告知動画、写真、SNS共有用の画像（`ogp.jpg`）

## 手元で見る

```bash
python3 -m http.server 8765
```

ブラウザで http://localhost:8765 を開く。

## 公開する前に

- 写真に写っている人に、掲載してよいか確認する
- 公開URL：https://fireparty.vercel.app/ （予備：https://tabixrich.github.io/fireparty/ ）。main に push すると両方に自動で反映される
- 日時・場所は今「調整中」
