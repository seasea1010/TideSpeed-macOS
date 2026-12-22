# Tidespeed macOS版

TidespeedのmacOS版をビルド・配布するためのリポジトリです。
本体のソースコードは [seasea1010/TideSpeed](https://github.com/seasea1010/TideSpeed) にあります。
このリポジトリのワークフローが本体をcheckoutしてmacOS版（arm64 / amd64 / universal のDMG）をビルドし、ドラフトリリースへアップロードします。

## ダウンロード

リリースページからDMGをダウンロードしてください。

- Apple Silicon（M1以降）: `Tidespeed-v<version>-macos-arm64.dmg`
- Intel Mac: `Tidespeed-v<version>-macos-amd64.dmg`
- どちらか分からない場合: `Tidespeed-v<version>-macos.dmg`（universal）

## 注意: 未署名です

このビルドはAppleの署名・公証（notarization）を受けていません。
初回起動時にGatekeeperの警告（「開発元を検証できないため開けません」等）が出ます。
開く場合は、Finderでアプリを右クリック（Control+クリック）して「開く」を選ぶか、
「システム設定 → プライバシーとセキュリティ」から許可してください。

## ライセンス

Tidespeedは [Gopeed](https://github.com/GopeedLab/gopeed) のフォークで、GPL-3.0です。
詳しくは本体リポジトリの [LICENSE](https://github.com/seasea1010/TideSpeed/blob/main/LICENSE) と
[NOTICE.md](https://github.com/seasea1010/TideSpeed/blob/main/NOTICE.md) を見てください。
Tidespeedの名前とアイコンはGPL-3.0の対象外です。
