---
title: 始める
---
# 初めに
このガイドでは、macOSでNimos 0.0.16以降を使い、わんコメのコメントをVOICEVOXで読み上げる手順を説明します。Nimosは合成した音声の再生にmpvを使います。

## 事前準備
### わんコメとVOICEVOXの用意
1. [わんコメ](https://onecomme.com/)と[VOICEVOX](https://voicevox.hiroshiba.jp/)をインストールし、起動します。
2. VOICEVOXで音声を再生できることを確認します。エディターを使わない場合は、[VOICEVOX ENGINE](https://github.com/VOICEVOX/voicevox_engine)と音声モデルだけでも利用できます。

### mpvの入手
1. [mpvのインストールページ](https://mpv.io/installation/)から、お使いのMacに合ったmacOS向けのアプリを入手し、展開します。
2. Finderでmpvアプリを **アプリケーション** フォルダに移動します。ホームフォルダ内の **アプリケーション** フォルダでも検出できます。

Nimosはmpvを自動で探すため、アプリの中身を開いてパスを調べる必要はありません。Homebrewの標準インストール先にmpvがある場合も自動で検出します。

## Nimosのダウンロードと必須の設定
1. [Nimosのリリースページ](https://github.com/hiyok0/Nimos/releases)の **Assets** から、お使いのMacに合ったZIPをダウンロードします。Appleシリコンは **arm64**、Intel Macは **x64** を選びます。どちらか分からない場合は、Appleメニューの **このMacについて** で確認できます。
2. ZIPを展開し、Nimosを **アプリケーション** フォルダに移動して開きます。
3. 出力先を指定したい場合はNimosアプリ内の **Settings** を開き、**再生デバイス** を選んで **設定を保存** を押します。特に指定しなければ **自動選択（既定）** のままで使えます。

macOSの警告で開けない場合は、公式のリリースページから取得したものか確認し、[Appleの案内](https://support.apple.com/ja-jp/102445)を参照してください。

## わんコメ側の設定
わんコメの **連携** メニューで **棒読みちゃん** タブを開き、**有効化** にチェックを入れます。

![連携メニューを開く](/assets/getting-started/onecomme-menu-renkei.png)
![連携メニュー](/assets/getting-started/onecomme-renkei.png)

- **ホスト名** は、同じMacなら **localhost**（つながらない場合は **127.0.0.1**）、同じネットワーク上の別の端末なら **Nimosを起動しているMacのIPアドレス** を指定します。
- **ポート番号** はNimosのトップ画面の表示に合わせます。初期値は50080ですが、使用中の場合は次の空きポートが使われます。

**接続テスト** を押して接続を確認し、わんコメからコメントを送って音が出ることも確認します。Nimosのウィンドウを閉じても読み上げは続きますが、アプリは終了しないでください。

参考：[わんコメ公開ドキュメント「棒読みちゃん連携」](https://onecomme.com/docs/feature/bouyomichan/)

## Nimos デフォルトの話者の設定
初期値は話者 ID **3** です。変更するには、Nimosアプリ内の **Settings** → **VOICEVOX ENGINE** で **話者 ID** の候補から選ぶか、使いたいスタイルのIDを入力して **設定を保存** を押します。候補が出ない場合は、VOICEVOXが起動しているか確認してください。

## Nimosの待受ポートを変更する
ポートがほかのアプリと重なる場合は、**Settings** → **本体設定** で **待受ポート** を変更して保存します。Nimosを終了して開き直し、トップ画面に表示された番号をわんコメ側にも設定してください。

## VOICEVOXの細かい設定
同じMacで標準設定のVOICEVOXを使う場合、接続先は **127.0.0.1:50021** のままで構いません。別のホストやポートを使う場合は、**Settings** → **VOICEVOX ENGINE** で変更します。ここで指定するのはVOICEVOXへの接続先で、わんコメが接続するNimosの待受ポートとは別です。

ほかの項目は[設定について](/docs/settings/)をご覧ください。
