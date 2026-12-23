<div align="center">

# LastCardCall

[English](README.md) · **日本語**

**合わせて、出して、最後の一枚を宣言する。**

1つのHTMLファイルで動く、テンポの速い4人用カードゲーム。色か数字を合わせ、ドローカードを重ね、誰かが手札をなくす前にLast Cardを宣言します。

he4dman個人のサイドプロジェクトです。アカウント不要、インストール不要。
ファイルを開けば遊べます。

[![Version](https://img.shields.io/badge/version-v1.6-blue)](https://github.com/he4dman/LastCardCall/releases/tag/v1.6)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://he4dman.github.io/LastCardCall/)

### [オンラインで試す](https://he4dman.github.io/LastCardCall/) &nbsp;·&nbsp; [リリースをダウンロード](https://github.com/he4dman/LastCardCall/releases/latest)

![LastCardCall](docs/screenshots/lastcardcall.png)

</div>

## ハイライト

- **4つのモード**: Quick Match、Wild Arena、2v2チーム戦、P2Pルーム
- **ハウスルール**: ドローのスタッキング、7-0の交換と回転、ジャンプイン、ブリッツタイマー
- **進行要素**: プレイでコインとトロフィーを獲得し、テーブルのテーマに使えます
- **オンラインでも手札は非公開**: 各プレイヤーが受け取るのは自分のカードだけです

## 新着情報

- **改名と移転**: このゲームは旧来の束から引退し、LastCardCallとして個人の
  単体リポジトリに移りました。名前と更新チェック先以外、ゲーム自体は
  変わっていません。同じブラウザなら旧版の保存データも引き継がれます。

## はじめ方

### 方法1: オンラインで遊ぶ

[ライブデモ](https://he4dman.github.io/LastCardCall/)を開いて遊んでください。

### 方法2: ダウンロードしてローカルで遊ぶ

[最新リリース](https://github.com/he4dman/LastCardCall/releases/latest)から
`LastCardCall.html`をダウンロードし、モダンブラウザで開いてください。
ファイルは自己完結型で、ソロプレイとローカルプレイはオフラインで動きます。

## 仕組みとプライバシー

オンラインルームはP2Pで、PeerJSシグナリングを使ってブラウザ同士を直接
つなぎます。ゲームサーバーもアカウントもありません。部屋コードを
一緒に遊ぶ相手に共有してください。

- **オンラインルームはインターネット接続が必要です**。シグナリング接続のためです。
  ソロプレイとローカルプレイは完全オフラインで動きます。
- **部屋の他のプレイヤーにはあなたのIPアドレスが見えます**。直接つなぐ
  P2P接続では常にそうなります。コードは信頼できる相手にだけ共有してください。
- **部屋はホストのブラウザが動かしています**。ホストが抜けると部屋は終わります。

どこにもアップロードされません。保存データはあなたの端末のブラウザ内に残ります。

## 既知の制限

- オンラインルームはPeerJSシグナリングのためインターネット接続が必要です
- 実機2台でのオンライン対戦はまだ未検証です
- 保存データはブラウザ内にあります。サイトデータを消すとプロフィールとコインも消えます

## ライセンス

MIT。[LICENSE](LICENSE)を見てください。内蔵ライブラリはそれぞれのライセンスに従います。
