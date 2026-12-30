# Hi there! I'm Enchan.

web engineer, amateur Swift lover, embedded system developer.
 
[![Qiita](https://img.shields.io/badge/Qiita-@Enchan-55C500?logo=Qiita)](https://qiita.com/Enchan)
[![Hatena blog](https://img.shields.io/badge/Hatenablog-enchan1207-00A4DE?logo=Hatena%20Bookmark)](https://enchan1207.hatenablog.com/)
[![Zenn](https://img.shields.io/static/v1?label=Zenn&message=Enchan1207&color=3ea8ff&logo=zenn)](https://zenn.dev/enchan1207)

What's "enchan"?  It is short for *enchant-code*. It is a desire to **enchant** people with my code.

## My recent projects

### [mgba_mcp](https://github.com/Enchan1207/mgba_mcp)

[![version](https://img.shields.io/github/v/release/Enchan1207/mgba_mcp)](https://github.com/Enchan1207/mgba_mcp/releases)

AIエージェントにGBAエミュレータ [mGBA](https://mgba.io) を操作させるためのMCPサーバ。

mGBAをサーバとして動かし、Unixドメインソケットを経由してMCPサーバと接続しています。エージェントに対しては、画面の取得やボタンの操作、フレームの進行などのツールを提供します。

### [VIEW-router](https://github.com/Enchan1207/view-router)

[![version](https://img.shields.io/github/v/release/Enchan1207/view-router)](https://github.com/Enchan1207/view-router/releases)

クレジットカード **VIEWカード** の[ご利用通知サービス](https://www.jreast.co.jp/card/function/usage_notice/?_gl=1*1uqmh9a*_gcl_au*ODA5Mjc3MjU2LjE3OTg0MjY2MzE.)で飛んでくるメールをCloudflare Email Routingで受け、Workerで処理したのちiOSのプッシュ通知として配信するWebシステム。

Cloudflareのコンポーネントを幅広く活用した例です。

### [swi_eeprom](https://github.com/Enchan1207/swi_eeprom)

[![version](https://img.shields.io/github/v/release/Enchan1207/swi_eeprom)](https://github.com/Enchan1207/swi_eeprom/releases)
[![Zenn](https://img.shields.io/static/v1?label=Zenn&message=posted&color=3ea8ff&logo=zenn)](https://zenn.dev/enchan1207/articles/0ecc7747316642)

GNDと通信線の2ピンで制御する不思議なEEPROM、AT21CS01を扱うライブラリ。プロトコルの説明などはZennにまとめています。

---

### [Cygnus](https://github.com/Enchan1207/Cygnus)

[<img src="https://github.com/Enchan1207/Cygnus/blob/master/banner.png" width="400" alt="rpi-buildroot banner">](https://github.com/Enchan1207/Cygnus)  
[![version](https://img.shields.io/github/v/release/Enchan1207/Cygnus)](https://github.com/Enchan1207/Cygnus/releases)
[![Zenn](https://img.shields.io/static/v1?label=Zenn&message=posted&color=3ea8ff&logo=zenn)](https://zenn.dev/enchan1207/articles/ac580ec2734183)

スクリプト言語**Lua**をSwiftプロジェクトに埋め込むためのパッケージ。Processing風の言語環境を提供する[macOS用のサンプルアプリ](https://github.com/Enchan1207/Cygnus/tree/demo-macOS)も提供しています。

---

### [rpi-buildroot](https://github.com/Enchan1207/rpi-buildroot)

[<img src="https://github.com/Enchan1207/rpi-buildroot/blob/master/banner.png" width="400" alt="rpi-buildroot banner">](https://github.com/marketplace/actions/rpi-buildroot)   
[![version](https://img.shields.io/github/v/release/Enchan1207/rpi-buildroot)](https://github.com/Enchan1207/rpi-buildroot/releases)
[![Zenn](https://img.shields.io/static/v1?label=Zenn&message=posted&color=3ea8ff&logo=zenn)](https://zenn.dev/enchan1207/articles/bdcbff1ba58943)

組込みLinuxのビルドシステム[Buildroot](https://buildroot.org/)を用いて、Raspberry Piのカスタムイメージを生成する GitHub Actions アクション。

---

### [botanist](https://github.com/Enchan1207/botanist)

[<img src="https://github.com/Enchan1207/botanist/blob/master/banner.png" width="400" alt="botanist banner">](https://github.com/Enchan1207/botanist)   
[![version](https://img.shields.io/github/v/release/Enchan1207/botanist)](https://github.com/Enchan1207/botanist/releases)
[![unittest](https://github.com/Enchan1207/botanist/actions/workflows/unittest.yml/badge.svg)](https://github.com/Enchan1207/botanist/actions/workflows/unittest.yml)

AVRマイコン向けに最適化された数式パーサと評価器。依存関係に [collection2](https://github.com/Enchan1207/collection2)、テストケースの実行に [avr-serial](https://github.com/Enchan1207/avr-serial) を使用しています。

---

### [CartUtil](https://github.com/Enchan1207/CartUtil)

[![version](https://img.shields.io/github/v/release/Enchan1207/CartUtil)](https://github.com/Enchan1207/CartUtil/releases)  

秋月電子・スイッチサイエンスのページに「ほしい物リスト」を追加するChrome拡張機能。  
manifestバージョンが古いので改善工事中。……といいつつ何年経ったんだろう……

---

## Latest Gists

GitHub Gist にスニペットやらちょっとした記事やらを投稿しています。

### [datetimeとタイムゾーンとpytzの話](https://gist.github.com/Enchan1207/8027e730caf486428843061a231f3418)

![lang:Python](https://img.shields.io/badge/language-Python-1A6CB3)

`datetime`モジュールの罠とその対策について

### [vCardファイルの怪](https://gist.github.com/Enchan1207/a15150027c6caa0f99038a87b90200d6)

スマホの連絡先ファイルってどんな形式になってるんだろ? から始まったとっても面倒なお話

## Contributions

I contributed to some OSSes little bit.

 - cloudflare/workers-sdk [#9454](https://github.com/cloudflare/workers-sdk/pull/9454)
 - honojs/website [#622](https://github.com/honojs/website/pull/622)
 - mattdonnelly/Swifter [#306](https://github.com/mattdonnelly/Swifter/pull/306)
