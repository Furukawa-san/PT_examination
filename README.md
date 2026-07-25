# 腰痛関連検査｜診断精度とFaganノモグラム

腰痛関連の理学療法検査について、尤度比から検査後確率を計算する静的Webアプリです。

## 特徴

- iPhone Safariを含むモバイル表示に対応
- 外部ライブラリやサーバー処理なし
- 入力値を外部へ送信しない
- 表と計算機が同じ検査データを参照するため、数値の二重管理がない
- GitHub Pagesのリポジトリ直下から公開可能

## ローカル確認

ファイルを直接プレビューするアプリではJavaScriptが無効になることがあります。ブラウザで確認する場合は、このフォルダで簡易HTTPサーバーを起動してください。

```powershell
python -m http.server 8000
```

その後、`http://localhost:8000/` を開きます。

## GitHub Pages

公開リポジトリの `main` ブランチ直下に配置し、Repository settings → Pages → Build and deployment で `Deploy from a branch`、`main`、`/(root)` を選択します。

## 注意

教育・臨床推論支援用です。診断や治療方針の決定には、患者ごとの所見と適切な診断基準を使用してください。
