# 3D-VaD（3D Viewer and Designer）PC 版 配布ページ

3D プリンタ用のモデルを見て・直して・書き出すアプリ「3D-VaD」の、Windows 用 EXE 版の配布ページです。

- **ダウンロード**: 右側の [Releases](../../releases) から最新版の `3D-VaD-<版>-windows-x64.zip`
- **インストール不要の Web 版**: https://3d-vad.amenomix.com/
- **使い方**: https://3d-vad.amenomix.com/guide

## 使い方

1. zip をダウンロードして、好きな場所に展開する（中の `_internal` フォルダも一緒に置いたままにする）
2. `3D-VaD\3D-VaD.exe` をダブルクリックする。専用のウィンドウで画面が開きます
3. 終わるときはウィンドウを閉じる（専用のウィンドウが使えない PC ではブラウザで開くので、画面の「ファイル ▾ → 終了」で終わります）

この PC の中（127.0.0.1）だけで動き、外からはつながりません。読み込んだファイルは
`%LOCALAPPDATA%\3D-VaD` に保存されます。消すときは、展開したフォルダとこのフォルダを削除するだけです。

## 「Windows によって PC が保護されました」と出たら

EXE には **AMENOMI Works** の名前でデジタル署名をしていますが、自己署名の証明書のため、
初回は SmartScreen の警告が出ることがあります。「詳細情報」→「実行」で起動できます。

## 本物かどうか確かめる

- `3D-VaD.exe` を右クリック →「プロパティ」→「デジタル署名」で、署名者が **AMENOMI Works**
- 「詳細」→「証明書の表示」→「詳細」の **拇印** が、各リリースの説明に書いた拇印と同じ
- zip の SHA-256 が、リリースに添付した `SHA256SUMS.txt` と同じ（PowerShell: `Get-FileHash <zip>`）

`AMENOMI-Works.cer` は見比べるための公開用の証明書です。信頼されたルート証明機関へ入れる必要はありません。

## ライセンス・ソース

3D-VaD は GNU General Public License v3.0 or later（GPL-3.0-or-later）です。zip の中の `LICENSE.txt` が本体の、
`THIRD_PARTY_LICENSES.txt` が同梱部品のライセンスです。

- 3D-VaD のソース: 各リリースに `3D-VaD-<版>-source.zip` を添付（その版の EXE と同じ内容のソース一式）
- 同梱している Gmsh（GPL-2.0-or-later）のソース: 各リリースに `gmsh-<版>-source.tgz` を添付

## 動作環境

Windows 10 / 11（64bit）。画面の表示に WebGL が使える最近のブラウザ（Edge / Chrome / Firefox）。

---

© AMENOMI Works. ／ https://amenomix.com/
