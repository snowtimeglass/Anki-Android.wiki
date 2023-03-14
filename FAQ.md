このドキュメントは、よくあるご質問をまとめたものです。

# AnkiDroidのインストール

### 最新版のAnkiDroidをインストールしたら、クラッシュするようになった。
アプリケーションのアンインストールや再インストールで解決することが多いので、まずは試してみてください。それでも解決しない場合は、[バグレポートのヘルプページ](https://ankidroid.org/docs/help.html)を参照してください。

また、[AnkiDroidの最後のアップデートが気に入らないのですが、どうすれば以前のバージョンに戻せますか？](https://github.com/snowtimeglass/Anki-Android/wiki/FAQ#ankidroid%E3%81%AE%E6%9C%80%E5%BE%8C%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88%E3%81%8C%E6%B0%97%E3%81%AB%E5%85%A5%E3%82%89%E3%81%AA%E3%81%84%E3%81%AE%E3%81%A7%E3%81%99%E3%81%8C%E3%81%A9%E3%81%86%E3%81%99%E3%82%8C%E3%81%B0%E4%BB%A5%E5%89%8D%E3%81%AE%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AB%E6%88%BB%E3%81%9B%E3%81%BE%E3%81%99%E3%81%8B) も参照してください。

### Google PlayでAnkiDroidが見つかりません。アプリが制限されているのでしょうか？

いいえ、AnkiDroidは制限されていません。インストールについては、[[インストールガイド|Installation]]を参照してください。

### AnkiDroidの最後のアップデートが気に入らないのですが、どうすれば以前のバージョンに戻せますか？

すべてのバージョンはAPKファイルとして提供されています。[[インストールガイド|Installation]]を参照してください。また、気になる点を[お知らせ](http://ankidroid.org/help.html)していただければ、修正するように努めます。

私たちの現在のリリースシリーズは2.15.xですが、もし
問題が発生しており、私たちがあなたのための修正に取り組んでいる場合は、以前の安定版リリース2.14.6の「パラレル」バージョンをインストールすることができます。[こちらのページ](https://github.com/ankidroid/Anki-Android/releases/tag/v2.14.6)にある「parallel A」を元のアプリと併存する形でインストールすることをお勧めします。
### Android Wear用のバージョンはありますか？
はい、Android Wearに対応した[AnkiWear for AnkiDroid](https://github.com/wlky/AnkiDroid-Wear)というオープンソースのサードパーティアプリが存在します。

### バージョン1.xからのアップグレード方法を教えてください。
AnkiDroidの1.xバージョン（2012年以降）からアップグレードする場合は、[1.xからのアップグレード手順](http://android.stackexchange.com/questions/116414/how-to-upgrade-my-ankidroid-flashcards-from-1-x-to-2-0)をお読みください。

# AnkiDroidを使う
### マニュアルはありますか？
はい、v2.3からはAnkiDroidのサイドドロワーにある「ヘルプ」項目をタップすると、お使いの端末でマニュアルが開きます。または、直接[こちら](http://ankidroid.org/manual.html)からも開くことができます。

### フラッシュカードの表と裏を入れ替えるにはどうしたらいいですか？
AnkiDroidのユーザーマニュアルの[こちらの項目](http://ankidroid.org/manual.html#reverseCards)をご覧ください。

### 反転カードだけを学習する方法を教えてください。
反転カードだけを学習するには、次の手順でフィルターデッキを作成します。メイン画面右上のメニューボタン(︙)をタップ > 「フィルターデッキを作成」 > デッキ名を入力 > 「検索」 > `deck:先ほど入力したデッキ名 card:2` のように入力 > 「OK」。

### どうすれば好きなときに正確にカードを勉強できますか!
AnkiDroidは、無駄な勉強時間を最小限にするために、[spaced repetition algorithm](https://en.wikipedia.org/wiki/Spaced_repetition)を使用しています。

カスタム学習セッション](https://ankidroid.org/docs/manual.html#filtered)を作成し、スケジュールアルゴリズムが推奨するカードに加えて特別な学習をすることができます。（例えば、近々行われるテストのために詰め込みたい場合）しかし、これらの機能を頻繁に使用している場合、間隔反復のパワーを十分に活用できていない可能性があります。

また、「カードブラウザ」を選択し、「プレビュー」を選択すると、コレクション内のすべてのカードをすばやく表示することができます。

Ankiのウェブサイトより。

> シンプルなフラッシュカードプログラムの主な目的は、紙のフラッシュカードでできるように、いくつかのコンテンツを入力し、カードをめくることができるようにすることです。

> 数枚のカードを勉強するためのシンプルなフラッシュカードプログラムを探している人が、Ankiに出会うことがあります。しかし、Ankiはシンプルなフラッシュカードプログラムという表現には当てはまりません。Ankiは、間隔反復学習（忘れそうな情報の直前に次の復習を予定するシステム）を実装するように作られており、学習をより効率的に行うことができます。フラッシュカードは、間隔反復学習を行うのに最も適した方法です。

> フラッシュカード」の部分だけを見て、「間隔反復学習」の部分を見ない人は、Ankiに挫折する可能性が高いです。しかし、Ankiを使った勉強は、多くの人が慣れ親しんでいるものとは異なるため、最初は複雑さに戸惑うことでしょう。

[詳しくはこちら](https://faqs.ankiweb.net/anki-is-not-showing-me-all-my-cards.html)

### 自動同期機能はありますか？
はい、デフォルトでは無効になっています。自動同期の設定については、[マニュアルのセクション](https://ankidroid.org/docs/manual.html#_ankidroid)を参照してください。

### カードが正しく表示されないのはなぜですか？
最も一般的な理由は、カードの[テンプレート](https://docs.ankiweb.net/templates/intro.html)が正しくないためです。これは、ユーザーが誤って既存のテンプレートを編集した場合、カード作成時に間違ったテンプレートが使用された場合、またはまれにユーザーのデータベースが破損した場合に発生する可能性があります。

カードテンプレートの編集は特に初心者に優しくないため、この問題を解決するにはAnkiの仕組みの基本的な理解が必要です。実際の編集は、Anki Desktop を使って簡単に行えますので、Anki Desktop のマニュアルの「基本」（https://docs.ankiweb.net/getting-started.html）セクションと「イントロビデオ」（https://docs.ankiweb.net/getting-started.html#videos）をよく確認してください。Anki Desktop をインストールできるパソコンがない場合は、「AnkiDroid からテンプレートを編集する」(https://docs.ankidroid.org/manual.html#customizingCardLayout) ことも可能ですが、小さな携帯端末では困難な場合があります。

注意: 単に外国語の文字や画像の表示に問題がある場合は、代わりに [カスタムフォント](https://github.com/ankidroid/Anki-Android/wiki/FAQ#instead-of-the-correct-character-to-display-a-square-is-shown-why-is-that) と [メディア](https://github.com/ankidroid/Anki-Android/wiki/FAQ#why-doesnt-my-sound-or-image-work-on-ankidroid) のセクションを参照してください。

### 同期しようとすると、タイムゾーンに関するエラーが発生するのはなぜですか？
AnkiWeb を正しく同期させるためには、時刻とタイムゾーンの両方が正しく設定されている必要があります。ほとんどのユーザーは、メインのAndroidの日付と時刻の設定で「自動日付と時刻」と「自動タイムゾーン」を有効にすれば、同期が正しく行われるようになります。

自動時刻設定と自動タイムゾーンを有効にしても、「お使いのデバイスの時刻はサーバーの時刻とxxx秒異なっています」などのエラーメッセージが表示される場合は、お使いのデバイスのタイムゾーンの定義が古い可能性があります。端末を最新のAndroidにアップデートすることで解決する場合もありますが、そうでない場合は、2つの解決方法が考えられます。

**タイムゾーン定義を自動的に更新するサードパーティツールを使用する（rootが必要です）**。

デバイスのルート化](https://duckduckgo.com/?q=why%20root%20your%20phone)が可能な場合は、この[TimeZone Fixer tool](https://play.google.com/store/apps/details?id=com.force.timezonefixer)を使用すると、自動的に問題が解決されます。

**デバイスの時刻を手動で設定する**。

デバイスのタイムゾーン定義を更新できない場合、デバイスの時刻を手動で設定する必要があります。これを行うには、メインのAndroidの日付と時刻の設定に移動し、自動日付と時刻、および自動タイムゾーンを無効にします。メッセージで指定された時間分だけ手動で時間を変更し（例えば、メッセージに3560秒と書かれている場合は、±1時間だけ時間を変更してみてください）、この新しい（しかし正しくない）時間で同期をもう一度試してみてください。不正確な時刻で同期ができるようになったら、正しい時刻で同期できるタイムゾーンを探します。

### Anki Desktop も必要ですか？
AnkiDroid は、Anki Desktop の完全な代替品ではなく、Anki Desktop で作成したカードを確認するためのツールとして主に設計されています。特に、デッキの変更やタグの適用など、複数のカードに対して一度に操作を行いたい場合は、[Anki Desktop](http://ankisrs.net/)が必要になります。

Anki Desktop の使い方がわからない場合は、「Anki Desktop と AnkiDroid の同期方法」（FAQ#how-do i-make-changes-to-my-collection-with-anki-desktop） を参照してください。


### デッキに画像や音声を追加するにはどうすればよいですか？
以下の[メディアセクション](FAQ#media)を参照してください。

### 教科書の特定の章を復習するなど、選択的な学習を行うにはどうすればよいですか？
最も簡単な方法は、[Anki Desktop](FAQ#do-need-anki-desktop-too) のブラウザを使用して、教材をサブデッキに整理することです。AnkiDroidで「デッキを作成」をクリックし、「PARENTDECKNAME::NEWSUBDECKNAME」という構文で新しいサブデッキを作成するか、Anki Desktopでデッキを作成して既存のデッキにドラッグ＆ドロップしてください。

また、AnkiDroidでは、デッキを開いて「カスタム学習」ボタンをタップし、「特定のタグに制限」を選択することで、特定のタグのカードだけを学習することができます。これにより、指定したタグのカードが入った新しい[フィルター付きデッキ](https://docs.ankiweb.net/filtered-decks.html)が自動的に作成されます。

### あるデッキの学習オプションを変更すると、他のデッキのオプションも変更されてしまうのですか!

Ankiには、複数のデッキ間でオプションを共有できる「[オプショングループ化機能](https://docs.ankiweb.net/deck-options.html#presets)」があり、デフォルトではすべてのデッキが同じオプショングループを共有しています。異なるデッキに異なる学習オプションを持たせたい場合は、デッキオプションの「グループ管理」で、各デッキに割り当てられたオプショングループを変更する必要があります。

新しいユーザーにとっては非常に直感的でないことだと思いますが、残念ながらこれが現在のAnki Desktopの動作方法であり、Anki Desktopとの整合性はAnkiDroidにとって非常に高い優先事項となっています。

### 答えを入力する、入力しない、正解を隠すにはどうしたらいいですか？
AnkiDroidユーザーマニュアル](http://ankidroid.org/manual.html#typeInAnswer)を参照してください。

### AnkiDroidのファイルがSDカードに保存されていますが、どのようにAnkiDroidを指すのでしょうか？
外付けSDカードはAnkiDroidの公式サポート外です。どうしても外付けSDカードを使いたい場合は、こちらの回避策(https://groups.google.com/forum/#!topic/anki-android/Eu7AXSQa6Es)が有効です。また、[github のこの問題](https://github.com/ankidroid/Anki-Android/issues/3106) も参照してください。

### Anki Desktop で自分のコレクションを変更するにはどうすればよいですか？
AnkiDroid ユーザーマニュアル](http://ankidroid.org/manual.html#AnkiDesktop) を参照してください。

### AnkiDroidで不要なタグを削除する方法を教えてください。
AnkiDroidのデッキリストのオーバーフローメニューから「データベースの確認」を実行することで、現在どのカードも使用していないタグを削除することができます。一部のカードで使用されているタグを削除したい場合は、それらのカードからタグを削除してからデータベースのチェックを実行する必要があります。その方法については、[このフォーラムのスレッド](https://groups.google.com/d/topic/anki-android/Kuu2UFnKZNQ/discussion)を参照してください。

### 環境設定が変更できない／時間が経つとリセットされる

これはAndroidの問題で、AnkiDroidをリセットする必要があります。システム環境設定→アプリケーション→マネージャーアプリケーション→AnkiDroidで、「データの削除」を選択してください。

### 異なるAnkiプロファイルを使用する方法
Anki デスクトップでは、複数の人が同じコンピュータを使用する場合（または、一人が自分のコレクションをいくつかのグループに分けたい場合）、異なるプロファイルを使用することができます。AnkiDroidは現在Ankiプロファイルの使用を公式にサポートしていませんが（[common request feature](https://github.com/ankidroid/Anki-Android/issues/2545)）、通常のAnkiDroidの他に複数のAnkiDroidを並行してインストールし、それぞれに固有のコレクションパスを設定すれば、同様の効果を得ることができます。

AnkiDroidの公式な並列版は随時公開されており、ほとんどの安定版には並列版が添付されています。以下から入手可能です。

* 最新の安定版並行リリース: https://github.com/ankidroid/Anki-Android/releases/latest
* 不安定な並行リリース: https://github.com/ankidroid/Anki-Android/releases

これらの並行リリースは手動で更新する必要があり、私たちはこれらのビルド済み並行バージョンのサポートを提供しませんが、これらはうまく動作し、多くの人が日常的に使用していることに注意してください。

### カードをなくした
あなたのカードが消えてしまったように見えますか？まだ携帯電話を燃やさないでください。AnkiDroidは定期的にバックアップをとっていますので、万が一このような事態になっても、すべて復元することができます。もしカードが消えた理由がわかっている場合は、[マニュアル](http://ankidroid.org/docs/manual.html#backups)でバックアップから復元する方法を参照してください。それ以外の方は、アプリによってカードが「削除」されたと誤解される一般的な理由について、以下をご確認ください。

1) スペースド・リピートの仕組みの誤解

Anki の間隔反復学習アルゴリズムの仕組みをよく知らないユーザーの中には、学習画面にカードが表示されなくなったことを、アプリによってカードが「削除」されたと誤解する人がいます。カードが消えたと思い込む前に、[カードブラウザ](https://ankidroid.org/docs/manual.html#browser)を開き、「すべてのデッキ」が選択されていることを確認し、そこで本当にカードがないことを確認してください。実際にカードがある場合は、「Ankiマニュアル」(https://docs.ankiweb.net/background.html#spaced-repetition)と「このFAQ」(https://github.com/ankidroid/Anki-Android/wiki/FAQ#how-can-i-study-my-cards-exactly-when-i-want-to)にある間隔反復学習スケジューリングアルゴリズムについて読んでみてください。

2) クラウド同期サービス利用時のユーザーエラーについて

AnkiWeb クラウド同期サービス」(https://ankidroid.org/docs/manual.html#AnkiDesktop) を使用する場合、Anki がローカルとオンラインのコレクション間の競合を自動的に解決できない状況が発生することがあります。この場合、AnkiDroid は、AnkiWeb からのダウンロードまたは AnkiWeb へのアップロードによって競合を手動で解決するように要求することがあります。誤ってボタンを押し、カードを紛失した場合は、[バックアップから以前のバージョンを復元する](https://ankidroid.org/docs/manual.html#backups) とマニュアルの[競合の解決](https://ankidroid.org/docs/manual.html#AnkiWebConflicts) のセクションを参照してください。

3) データが壊れる

ファイルシステムのエラーや、リムーバブルSDカード（公式にはサポートされていません）の使用により、ごく稀にAnkiDroidのデータベースが破損することがあります。このような場合、AnkiDroidはデータを復元するための手順を案内しますが、ここで間違ったオプションを選択した場合は、いつでも[自動バックアップ](https://ankidroid.org/docs/manual.html#backups)のいずれかから復元することができます。

4) デバイスストレージの設定変更

AnkiDroidはデフォルトで端末の*ユーザー保存領域*にデータを保存します（写真やダウンロードが入る場所と同じです）。この場所はアプリケーションのインストール先とは異なるため、AnkiDroidをアンインストールして再インストールしても、通常フラッシュカードのデータには影響がありません。AnkiDroidのディレクトリがフラッシュカードデータのない新しい場所に変更された場合、そこに新しい空のコレクションが作成され、フラッシュカードがすべて失われたように見えるかもしれません。

可能性は低いですが、デバイスのストレージ設定が変更され、上記のデフォルトのストレージ場所が変更され、フラッシュカードデータが古い場所に残っている可能性があります。また、過去に手動でAnkiDroidのディレクトリを変更した（例：リムーバブルSDカードに変更した）ために、現在問題が発生している可能性もあります。

いずれにせよ、デバイスに複数のパーティションがある場合、ファイルエクスプローラーで「AnkiDroid」という名前のフォルダが別の場所に2つ見つかるかどうか見てみるとよいでしょう。2つ目の場所が見つかった場合、その中にフラッシュカードデータが入っている可能性がありますので、そこからバックアップの1つを復元することができます。AnkiDroidの設定 > 詳細 > AnkiDroidディレクトリ`で、AnkiDroidがデータを見つけるために期待する現在の場所を見つけることができますので、変更しないことを強くお勧めします。

### ヘルプ! 私のコレクションが壊れてしまった!
データベースの破損は、時折、ごく少数のユーザーに起こる可能性があります。このような場合は、次のような対処をお勧めします。

1. 1. デバイスのAnkiDroidフォルダのバックアップコピーを作成する。バックアップはPCやGoogle Driveに保存し、以下の手順がうまくいかない場合にサポートチームが対応できるようにしてください。

1. メインデッキリストのメニューから「バックアップから復元」を選択し、問題が発生する前のタイムスタンプを持つ最新のバックアップを選択します。

1. リストアが正常に完了したら、「データベースの確認」を実行し、こちらも正常に完了するか確認します。成功した場合、これで完了です。そうでない場合は、さらに古いバックアップからの復元を試みます。

バックアップからの復元が不可能な場合、AnkiDroid フォルダ内の collection.anki2 ファイルをコンピュータにコピーし、[Anki のメインドキュメント] () の指示に従って手動でデータベースを「修正」することができます。
メインAnkiドキュメント](https://docs.ankiweb.net/files.html#corrupt-collections)に従ってください。

### 古いデバイスから新しいデバイスにデッキをコピーする方法は？
**方法1：AnkiWeb クラウド同期を使用する（推奨）***。

マニュアル](https://ankidroid.org/docs/manual.html#_via_cloud_sync)に従って、既存のデッキ（古い Android デバイス）を新しい AnkiDroid インストールに同期してください。

**方法 2: エクスポート > インポート**。

古い端末から.apkgファイルとして[エクスポート](https://ankidroid.org/docs/manual.html#exporting)して、新しい端末に好きな方法でコピーし、マニュアルの[インポート手順](https://ankidroid.org/docs/manual.html#importing)に従って新しい端末にこのファイルをインポートしてください。

### Zeemoteを使用するにはどうしたらいいですか？
Zeemote JS1 Controller」(http://zeemote.com/)は公式にはサポートしていませんが、「Bluez IME」(https://play.google.com/store/apps/details?id=com.hexad.bluezime)というサードパーティアプリを使って、AnkiDroidとZeemoteのペアリングに成功したというユーザーもいらっしゃいます。

AnkiDroidの非常に古い開発バージョンでは、Zeemoteのネイティブサポートがありましたが、ライブラリがオープンソースでないため、AnkiDroidのGPLライセンスと互換性がなく、削除されました。プラグインでZeemoteや他のコントローラのサポートを追加する取り組みがありました。残念ながら当時は新しいバージョンにマージする作業が必要でしたが、時間的な制約から実現されず、現在はさらに遠ざかっています。

もし誰かがその作業を続けたいのであれば
[マージされていないコミットはこちら](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fankidroid%2FAnki-Android%2Fcommit%2Ff899cb98f6fb90c1b4d5d48aff786e813adcf237&sa=D&sntz=1&usg=AFQjCNGmi_WBEvhq55r7DGHEwwmTb-JaWA) コントローラのプラグインインターフェース
と [ここにZeemoteコントローラ用のプラグインがあります](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Finiju%2FAnkiDroid-Zeemote&sa=D&sntz=1&usg=AFQjCNF8ASmfUyI_oM-1mMq1lhBYbqGfRQ)

### ハードウェアコントローラを使用できますか？
Anki Desktop に存在する基本的なキーボードショートカットは、Bluetooth キーボードですでに動作するはずです。サードパーティのアプリを使用して、コントローラのボタンをキーボードイベントにリマップすることで、他のコントローラを使用することができるはずです。詳しくは、[こちら](https://github.com/ankidroid/Anki-Android/issues/3600) と [こちら](https://github.com/ankidroid/Anki-Android/issues/3021#issuecomment-160243369)を参照してください。

### DeckPickerの背景を削除するには？

AnkiDroid フォルダ内の `deckPickerBackground.png` を削除してください。

### Error: copyFileToCache() failed (Perhaps out of storage space)

AnkiDroidの古いバージョンでは、長いUnicodeのファイル名を正しく扱えません。ファイル名を英語に変更して再度試してみてください。[#6137](https://github.com/ankidroid/Anki-Android/issues/6137)

# メディア

### AnkiDroidでメディアファイルを使用するにはどうすればよいですか？
推奨される方法は、総合的なメディアエディタ機能を持つAnki Desktopを使用することです。Anki Desktopでコレクションを編集する方法については、[上記FAQ](FAQ#how-do-i-make changes-to-my-collection-with-anki-desktop) を参照してください。

AnkiDroid v2.2からは、カードを編集してフィールドの右側にあるメディアボタンをタップすると、AnkiDroidから直接デッキに画像やサウンドを追加することも可能です。少し古い動画ですが、この新しいメディアエディターの主な機能は、[このyoutube動画](http://youtu.be/bVh2xEYKvRI)で紹介されています。

Anki Desktopでカードにメディアを添付すると、プログラムはメディアファイルをcollection.mediaフォルダに入れることに注意してください（詳しくは[Anki Desktopのマニュアル](https://docs.ankiweb.net/media.html#media)を参照してください）。そのため、Anki Web を使用する場合は、Anki と AnkiDroid の両方で「音声と画像も同期する」オプションが有効になっていることを確認する必要があります。

### Google 画像から写真を追加するにはどうすればよいですか？
2015年11月以降、Googleは私たちが使用していた[無料画像検索API](https://developers.google.com/web-search/?csw=1)を無効にしています。**Googleが提供する無料の代替API**はなく、有料の「カスタム検索」APIもAnkiDroidで使用することは不可能です。残念ながら、これについてはどうすることもできません。

より良い解決策が見つかるまでは、以下のように手動で画像を追加する必要があります。

0. ブラウザでimages.google.comを開く
0. 追加したい画像を検索し、開きます。
0. 画像をロングタップし、保存を選択する
0. AnkiDroidからギャラリーから新しい画像を追加し、ダウンロードしたばかりの画像を選択します。

注：写真に加えてダウンロードした画像を表示するために、ギャラリーアプリを設定する必要がある場合があります。

### Android バージョンをアップデートしたら、イメージオクルージョンが機能しなくなった
Anki desktop 用の [image occlusion plugin](https://ankiweb.net/shared/info/2006541756) の古いバージョンには、無効な .svg 画像を生成する [バグ](https://github.com/tmbb/image-occlusion-2/pull/12) がありました。これらの無効な画像は、古いバージョンのAndroidでは問題なく表示されていましたが、新しいバージョンのAndroid（または特にAndroidシステムのWebview）では、これらの無効な画像を表示することができなくなりました。

プラグインをアンインストール/再インストールして、最新のバージョンに更新し、プラグインによって生成された新しい画像がAndroid上で正しく表示されるようにしてください。

既存の画像を修正するために、Matt Restko 氏が作成した [python script](https://github.com/mrestko/image-occlusion-svg-fix) を実行することができます。python がインストールされていること](https://www.python.org/downloads/) を確認し、彼の github リポジトリの指示にしたがってください。スクリプトが終了すると、こう表示されるはずです。

```
m個のイメージオクルージョンファイルが見つかりました。
修正したファイル数 n
```

m と n がともに 0 より大きい場合、スクリプトは動作しており、あとは [ファイルを Android デバイスにコピーする](https://github.com/ankidroid/Anki-Android/wiki/FAQ#why-doesnt-my-sound-or-image-work-on-ankidroid) だけとなります。画像オクルージョンのアドオンや壊れたsvg画像の修正については、弊社では直接サポートできませんのでご了承ください。

### メディアファイルが多すぎて、デバイスにコピーできません。
残念ながら、古い Android デバイスや多くのリムーバブルストレージカードでデフォルトで使用されている FAT ファイルシステムでは、1 つのフォルダに保存できるファイルの数に制限があります。何千ものメディアファイルをコレクションしている場合、このことに気がつくかもしれません。

お使いのデバイスがサポートしており、外部ストレージカードがある場合、最良の解決策は、SDカードをExFATとしてフォーマットすることです。SDカードを取り出して、PCでフォーマットする必要があるかもしれません。

お使いのデバイスがExFATをサポートしていない場合、この問題の回避策として、異なるファイルシステムをマウントできるサードパーティアプリ（例えば[Paragon](https://play.google.com/store/apps/details?id=com.paragon.mounter)など）を使用する方法があります（ルートアクセスが必要です）。NTFSとExt4フォーマットも動作するはずです。

公式にはサポートされていませんが、メディアファイルをサブフォルダに整理するという解決策もあります。もちろん、サブフォルダへの参照を含むようにノートを更新することも必要です。

### 多くのメディアファイルがあり、デバイスとの同期に時間がかかりすぎます。

メディアファイルの数が多く、AnkiWeb経由の同期に時間がかかる場合、以下の手順でAnkiDroidのメディアコレクションファイルを手動で同期することが可能です。

1. AnkiDroidの「設定」→「AnkiDroid - 一般設定」→「同期時にメディアを取得」で、一時的にメディアの同期を無効にする。これは、AnkiWebにすでにメディアをアップロードしている場合、ダウンロードに手間取ることなく、後のステップでAnkiDroidを開くことができるようにするためのものです
1. AnkiDroid/collection.media`にある、携帯電話のメディアコレクションを探します。
1. 他のAnkiクライアントから必要なメディアを`AnkiDroid/collection.media`フォルダに転送します。USBまたはFileZillaやAndroid SFTPアプリケーションのような様々なソフトウェアでSFTP経由で行うことができます。
1. すべてのファイルを転送した後、AnkiDroidを開き、`...`メニューから`Check media`を押してください。手動でファイルを転送してもデータベースは更新されないので、`AnkiDroid/collection.media`に追加したメディアでAnkiDroidのデータベースを更新します。
1. 手動で転送してもデータベースは更新されません。この機能を有効にすると、AnkiDroidからAnkiWebにメディアを完全同期する必要があります。ただし、他のAnkiクライアントからメディアを完全同期する場合はこの限りではありません。

### AnkiDroidで音や画像が出ないのはなぜですか？

#### 共有デッキ

AnkiDroidに読み込まれた共有デッキからこの問題が発生した場合、読み込まれたカード/デッキに問題があります。デッキの作者に連絡するか、ノートを編集して「カード」を選択し、不足しているファイルへの参照を削除してください。

#### 同期

AnkiWeb Syncでデッキを同期している場合。

AnkiWeb上でメディアが正しく動作するかどうか確認してください。
* AnkiWeb でメディアが動作しない場合は、メディアのアップロードに問題がある可能性があります。Anki Desktop からアップロードした場合は、Anki Desktop のマニュアルを読むか、[Anki Desktop サポートサイト](https://faqs.ankiweb.net/)に問い合わせると、解決する場合があります。
* AnkiWeb 上でメディアが動作する場合は、以下の方法をお試しください。
   * ファイルマネージャー（下記参照）を使用して、ファイルが `AnkiDroid/collection.media` に存在することを確認してください。
       * 設定 - AnkiDroid - Fetch media on sync` が選択されており、メディアの同期が完全に完了していることを確認してください（初回の同期には時間がかかります）。
       * AnkiDroid/collection.media`にアクセスし、シンクを実行してください。このフォルダにさらにファイルが追加されている場合は、正常に同期が完了するまで同期を行ってください。
       * 最後の手段として、Anki Desktop の `collection.media` フォルダからメディアファイルをコピーしてください。
   * ファイルが `collection.media` に存在し、まだ表示されない場合。
       * ファイルが `collection.media` に存在し、それでも表示されない場合： * ファイルが Android のサポートするコーデック（下記参照）でエンコードされていることを確認してください。
       * それでも問題が発生する場合は、[お問い合わせ](https://groups.google.com/g/anki-android) をしてください。


#### 外部コンテンツ

ファイルをインターネットから `http` で読み込む場合は、`https` の URL で読み込みます。HTTPS が利用できない場合は、Anki Desktop アドオンにより、これらのリンクを自動的にローカルファイルに変換することができます: https://ankiweb.net/shared/info/1293255374

タグを使用します。net::err_CLEARTEXT_NOT_PERMITTED` です。

### どのファイルマネージャーを使うべきですか？
Android 6 以降のほとんどのデバイスには、ファイルエクスプローラが内蔵されています（`設定 -> ストレージとメモリ -> エクスプローラ`のようなもの）。もしお使いのデバイスにエクスプローラが内蔵されていない場合は、お好きなファイルマネージャをお使いください。例えば、[こちら](https://www.tomsguide.com/us/pictures-story/518-best-android-file-managers.html) では、さまざまな推奨ファイルエクスプローラのリストが紹介されています。私たちは個人的に[Simple Explorer](http://forum.xda-developers.com/showthread.php?t=2330864)のようなフリーでオープンソース（FOSS）のファイルマネージャを使用することをお勧めします。

### しかし、AnkiDroidは私のメディアを再生することができません。

Android プラットフォームは、以下の画像形式をサポートしています。
```
JPEG (.jpg)、GIF (.gif)、PNG (.png)、BMP (.bmp)
```

以下のオーディオフォーマット
```
3GPP（.3gp）、MPEG-4（.mp4、.m4a）、3GPP（.3gp）、MP3（.mp3）、タイプ 0 および 1（.mid、.xmf、.mxmf）、RTTTL/RTX（.rtttl、.rtx）、OTA（.ota）、iMelody（.imy）、Ogg（.ogg）および WAVE （.wav）. 
```

および以下のビデオフォーマット（ビデオデッキの例は[こちら](https://github.com/ankidroid/Anki-Android/raw/develop/tools/test-decks/video.apkg)を参照してください）。
```
H.263 または MPEG-4 SP コーデックを持つ .3gp ファイル、H.263 コーデックを持つ .mp4 ファイル
```

メディアファイルの形式は、これらのいずれか、または、お使いのデバイスの [Android Core Media Formats](http://developer.android.com/guide/appendix/media-formats.html#core) のリストに含まれている必要があります。

メディアファイルが物理的にデバイス上にあり、サポートされている形式のいずれかであり、Anki Desktop で適切に再生されることを確認した場合、1 つの可能性として、[サポートされていない機能](https://docs.ankiweb.net/importing. html#importing-media）を使用している可能性があります。Anki Desktopでは、ファイルのパスのパターンをテンプレートにコーディングします。

もしフィールドにメディアリファレンスを使用しなければならない場合、例えば大量のノートがあり、特定のフィールドの内容に基づいて特定の命名規則を使用している場合、[検索と置換機能](https://docs.ankiweb.net/browsing.html#find-and-replace)を使用するか、代わりに `[sound:{{Word}}.mp3]` という式を新しいフィールドに一括レンダリングできる [Anki Desktop 用アドオン](https://github.com/timrae/anki-replaceall) を使用する必要があります。このアドオンを使用する前に、必ずバックアップをとってください。

### 表示する正しい文字の代わりに、四角が表示されています。なぜでしょうか？

デフォルトでは、Android は Unicode 文字セットを完全にサポートしていないため、これらの文字を表示する方法がわからないからです。Android がサポートする Unicode の一部は、特定のデバイスとそのデバイスが配布されている場所に依存します。もし、ある特定の言語のサポートを追加したい場合は、以下のカスタムフォントのセクションを参照してください。

<!-- AnkiDroidからリンクされているこの見出しを変更しないでください -->。
### なぜ画像にプロトコルが必要なのでしょうか？

技術的な理由により、httpsを指定せずにsrc="//"`を使用して画像を読み込むことは、AnkiDroidではサポートされていません。[#6102](https://github.com/ankidroid/Anki-Android/issues/6102)

カードを編集して `https` を追加してください。例えば、変更してください。

<img src="//upload.wikimedia.org/wikipedia/commons/thumb/5/50/6.1_Russian_road_sign.svg/50px-6.1_Russian_road_sign.svg.png" />` に変更してください。

から

`<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/6.1_Russian_road_sign.svg/50px-6.1_Russian_road_sign.svg.png" />` に変更しました。

### 通知が来ないのですが？

AnkiDroidの2.8バージョンでは、リマインダー通知はウィジェットに接続されています。通知を受け取るには、ランチャーのホーム画面のどこかにウィジェットを配置する必要があります。ウィジェットをインストールした後、環境設定でリマインダーを設定すると、通知を受け取るようになります。

バージョン2.9では、ウィジェットの有無にかかわらず、通知が機能するはずです。さらに、「デッキグループごと」の通知を有効にするオプションもあります。一般的な通知とは異なり、デッキごとの通知は、ユーザーが設定した最低期限カード数でトリガーされ、1日の特定の時間帯に1回だけアラーム形式で通知されます。これらの通知を有効にするには

1. デッキリストを開く
2. 通知させたいデッキを長押しする。
3. オプション->リマインダーで、この機能を有効/無効にしたり、リマインダーの時間を設定することができます。

バージョン2.9では、一部のユーザーから通知に関する[問題](https://github.com/ankidroid/Anki-Android/issues/5535)が指摘されています。バージョン2.10.2以降、これらの問題は解決されているようです。問題がある場合は、必ず最新のバージョンにアップデートしてください。

### カスタムフォントを使用するにはどうしたらいいですか？
新しいフォントの追加方法は、[AnkiDroidマニュアル](http://ankidroid.org/manual.html#customFonts)を参照してください。

AnkiDroid 1.xの[[旧カスタムフォント使用方法|AnkiDroid-1.x-custom-fonts]]は堅牢でないため公式サポート外ですが、概ね動作しますので、ご希望の方は引き続きご使用ください。

### マニュアルの指示に従いましたが、カスタムフォントが動作しません。
カスタムフォントの問題をデバッグするためのヒントを以下に示します。

1. 1. カスタムROMを使用せず、Androidバージョン4.4+を使用すると最良の結果が得られます。
1. Android System Webview](https://play.google.com/store/apps/details?id=com.google.android.webview)の最新版を使用していることを確認してください（執筆時点では46.xです）。
1. マニュアル](http://ankidroid.org/manual.html#customFonts)で推奨されている方法を使用する (代替方法ではない)
1. AnkiDroid の設定] > [フォント] で、[デフォルトフォント] が "System default" に、[デフォルトフォントの適用] が "When no font specified on flashcard" になっていることを確認する。
1. Anki DesktopとAnkiWebの両方でフォントが正しく表示されることを確認します。
1. AnkiDroid/collection.mediaフォルダにフォントファイルが正しく存在し、Anki Desktopのcollection.mediaフォルダのフォントと同じ名前であることを確認します（いずれかのクライアントで「fetch media on sync」を無効にしていると、AnkiDroidにフォントが自動的にコピーされません*）。
1. フォントには .ttf という拡張子がついているものもありますが、実際には .ttc などの別の形式であり、一部のデバイスで動作しないことが確認されています。Google Notoなどの公式オープンソースフォントのみを使用することをお勧めします。
1. AnkiDroidのアンインストールと再インストールをお試しください。
1. Google Noto](https://www.google.com/get/noto/)などのGoogle公式フォントをテスト用に使用してみる。
1. Google Notoは動作するが、あなたのカスタムフォントが動作しない場合、あなたのフォントがデバイスにサポートされていないことを意味します。このトリック](https://groups.google.com/d/msg/anki-android/svgWDMukz1s/XQFk0057AFcJ)を使って、フォントを編集して対応させることができます。それでもうまくいかない場合は、「別のフォント」(https://github.com/ankidroid/Anki-Android/wiki/Freely-distributable-fonts)を使用する必要があるかもしれません。

上記をすべて試してもうまくいかない場合は、ここか[サポートフォーラム](https://groups.google.com/forum/#!forum/anki-android)に次の情報を含めて新しい問題を投稿してください。

0. AnkiDroidのバージョン、Androidのバージョン、Androidシステムのウェブビューのバージョン、携帯電話のモデル番号、あなたが行った改造の詳細。
0. Anki Desktop からエクスポートしたサンプルデッキ（.apkg ファイル）（問題を再現するカード*1 枚を含む
0. 使用しようとしているフォントの名前とリンク
0. 上記のプロセスの各ステップの結果（できればスクリーンショットを含む



### TTS（Text-to-speech、音声読み上げ）機能の音が出ません

AnkiDroidはバージョン2.9から、TTS（音声読み上げ）機能に新しいAndroidシステムAPIを使用しています。この変更に伴い、一部のユーザーのデバイスでTTS機能が働かなくなりました。これはAnkiDroidの問題ではなく、端末のTTS設定の問題です。

まず、端末の設定でTTSが機能しているかどうかを次の手順で確認してください：端末の[設定] -> [言語と入力] -> [テキスト読み上げの出力] -> [再生]（音声が流れるかを確認）

TTSエンジンのアップデートをアンインストールすることで、動作することを確認したユーザーもいます。システム環境設定 -> アプリと通知 -> Google音声合成エンジン -> オプションメニュー -> アップデートのアンインストール

TTSのパッケージを再ダウンロードすることで、正常に動作することを確認したユーザーもいます。システム環境設定 -> システム -> 言語と入力 -> 音声合成出力 -> 優先エンジン設定 -> 音声データのインストール -> 該当する音声を選択 -> 削除、再ダウンロード

### AnkiDesktop と AnkiDroid で TTS を使用するには、次のようにします。
フィールド ``Front`` の場合

```html
{{Front}}

<div id="anki_tts">{{tts en_US voices=Apple_Samantha,Microsoft_Zira speed=1.0:Front}}</div>

<div id="ankidroid_tts" style="display:none;">
    <tts id="tts_tag" service="android" voice="en_US">{{Front}}</tts>
</div>

<script>
 if (document.documentElement.classList.contains("android")) {
       document.getElementById("anki_tts").innerHTML = "";
 } else {
       document.getElementById("ankidroid_tts").innerHTML = "";
 }
</script>
```


### 同期がうまくいかない

この現象が発生する理由はいくつかあります。

* AnkiWeb（または同期サーバ）との間のポートがファイアウォールでブロックされていないことを絶対に確認してください。例えば、国によってはファイアウォールがあり、接続をブロックしている場合があります。
* AnkiWeb アカウントに直接ログインできることを確認してください（https://ankiweb.net/account/login）。
* 信頼できるネットワーク（自宅、オフィス、公共無線 LAN ポイントではない）で試してください。
* カウントがずれている場合、タイムゾーンの問題である可能性があります。AnkiDroid 2.15では、設定→詳細設定→v2スケジューラを有効にして、新しいタイムゾーンのサポートを有効にしてください。Anki Desktopの設定で、"legacy timezone support "を無効にします。同期して、1日後にカウントが再び同期されるはずです。
* Android 4.x または 5.x を使用している場合、AnkiDroid のバージョンが、[AnkiWeb の 2 月の要件である TLS1.2 以上の暗号化の使用](https://github.com/ankidroid/Anki-Android/issues/5623)に適合している必要がありま す。現在、AnkiDroid 2.9.2 以降、または 2.10alpha23 以降が【対応】しています(https://github.com/ankidroid/Anki-Android/pull/5658)。安定版は2020年2月3日現在、一般に入手可能ですが、[ベータテストの方法はこちら](https://docs.ankidroid.org/manual.html#betaTesting)に従ってアルファ版を入手することも可能です。2011年以降のAndroid 4.0.x (API15) はTLS1.2を全くサポートしていないため、AnkiWebと同期できません。新しいバージョンのAndroidを使用できない場合は、[カスタム同期サーバ](https://github.com/tsudoko/anki-sync-server) を使用できる可能性があります。

### サブデッキやフォルダーを作成する方法を教えてください。

**AnkiDroid 2.11**: デッキを長押しして、コンテキストメニューから「サブデッキを作成」を選択することができます。

**Anki 2.11以前**の場合

AnkiDroidはサブデッキ/フォルダを非常によくサポートしていますが、作成には少しコツがいります。

子デッキの名前には「Parent::Child」のような特別な命名規則を使用します。

具体的な例として、「英語」を学習するフォルダがある場合、「英語」という名前のデッキを作成し、「英語::動詞」「英語::名詞」などを作成することができます。そして、「English」という親デッキの子デッキとして「Verbs」「Nouns」が表示されます。

検索用語: サブデッキ、サブデッキ

# AnkiDroidにアドオンが欲しい

AnkiDesktopがAdd-Onsに対応していることは理解しています。しかし、AnkiDroidは同じようにAdd-Onsをサポートしませんし、することもできません。モバイルオペレーティングシステムは、アプリケーションにパッケージされていないコードをダウンロードして実行することを許可しません。iOSもAndroidもこれを許さず、デスクトップのセキュリティの惨状（ウイルスや暗号ランサムなど）を考えれば、ご理解いただけると思います。唯一の例外はHTMLとJavascriptで、AnkiDroidはJavascriptアドオンのサポートに取り組んでいます。まだ開発中ですが、[AnkiDroid Javscript API here](https://github.com/ankidroid/Anki-Android/wiki/AnkiDroid-Javascript-API)に詳細な情報が掲載されています。

Some Anki Add-ons can be made using [genanki](https://github.com/kerrickstaley/genanki) and [pyodide](https://github.com/iodide-project/pyodide) for AnkiDroid as web app.
<br>例えば
- [image occlusion in browser](https://github.com/infinyte7/image-occlusion-in-browser)
- [ocloze: cloze overlapper in browser](https://github.com/infinyte7/ocloze)

AnkiDroidのWebアプリのようなAdd-onsを作りたい方は、こちらをご覧ください。
<br>[Create Addon in browser for Anki](https://github.com/infinyte7/Create-Addon-in-browser-for-Anki)

# Advanced formatting tips
フォーマット wiki ページ](https://github.com/ankidroid/Anki-Android/wiki/Advanced-formatting) には、次のような高度なフラッシュカードフォーマットを実現するための例があります。

* カードを中央揃えにする
* 再生オーディオボタンを隠す
* ナイトモードでの色のカスタマイズ
* [自動ナイトモード色反転を削除する](https://github.com/ankidroid/Anki-Android/wiki/Advanced-formatting#customize-night-mode-colors)
* および大いに多く

検索用語 _nightmode ナイトモード、反転、色_。
# AnkiWebのメールを忘れてしまった場合の対処法

**キーワード**: ユーザー名

## Anki Desktop にログインしている場合

Ankiでは、`ツール - 環境設定 - ネットワーク`にメールが表示されます。

## そうでない場合

すべてのメールアカウントから、`ankiweb.net` からのメールを検索します。通常、クエリは `from:ankiweb.net` のようになりますが、メールプロバイダに依存します。もし、メールが見つかれば、そのメールアドレスを使ってAnkiWebにサインアップしたことになります。



# その他の質問

メインページの[Help](http://ankidroid.org/docs/help.html)をご参照ください。

***

www.DeepL.com/Translator（無料版）で翻訳しました。

***



Original: https://github.com/ankidroid/Anki-Android/wiki/FAQ

Mike Hardy edited this page on Nov 10, 2022 · [122 revisions](https://github.com/ankidroid/Anki-Android/wiki/FAQ/_history)

<!--
This document contains a list of frequently asked questions.

# Installing AnkiDroid

### After installing the latest version of AnkiDroid, it starts crashing
Please first try uninstalling / re-installing the application, as this often fixes such problems. If the issue persists, see the [bug reports help page](https://ankidroid.org/docs/help.html).

Also see: https://github.com/ankidroid/Anki-Android/wiki/FAQ#i-dont-like-the-last-update-of-ankidroid-how-can-i-return-to-a-previous-version

### I cannot find AnkiDroid on Google Play. Is the app restricted in some way?

No, AnkiDroid is not restricted in any way, see the [[installation guide|Installation]] for help with installing.

### I don't like the last update of AnkiDroid, how can I return to a previous version?

All versions are available as APK files, see the [[installation guide|Installation]]. Don't forget to [let us know](http://ankidroid.org/help.html) what bothers you, and we will try to fix it.

Our current release series is 2.15.x, but you may install a "parallel" version of the previous stable release 2.14.6 if you are experiencing a problem and we are working on a fix for you. We suggest parallel "A") side by side which you will find here: https://github.com/ankidroid/Anki-Android/releases/tag/v2.14.6

### Is there a version for Android Wear?
Yes, there is an open source 3rd party app called [AnkiWear for AnkiDroid](https://github.com/wlky/AnkiDroid-Wear) that offers support for Android Wear.

### How do I upgrade from version 1.x?
If you wish to upgrade from an old (2012 and older) 1.x version of AnkiDroid, please read these [1.x upgrading instructions](http://android.stackexchange.com/questions/116414/how-to-upgrade-my-ankidroid-flashcards-from-1-x-to-2-0).

# Using AnkiDroid
### Is there a manual?
Yes, starting from v2.3, tap the "Help" item in the side drawer in AnkiDroid to open the manual on your device, or you can open it directly [here](http://ankidroid.org/manual.html)

### How can I swap the front and back of my flashcards?
See the [AnkiDroid user manual](http://ankidroid.org/manual.html#reverseCards)

### How to study only reverse cards?
To study only reverse cards, you can create a filtered deck. Tap the menu button in the upper right corner > Create filtered deck > choose a name > Seach > type `deck:your_deck_name card:2`.

#### Как повторять только обратные карточки?
Чтобы повторять только обратные карточки, можно создать фильтрованную колоду. Коснитесь кнопки меню (три точки) в верхнем правом углу > Создать фильтрованную колоду > придумайте название > Запрос > введите `deck:your_deck_name card:2`.

### How can I study my cards exactly when I want to?!
By design, AnkiDroid uses a [spaced repetition algorithm](https://en.wikipedia.org/wiki/Spaced_repetition) to minimize the amount of wasted study time.

You can create [custom study sessions](https://ankidroid.org/docs/manual.html#filtered) in AnkiDroid, where you can do extra study in addition to the cards recommended by the scheduling algorithm (for example if you have an upcoming test that you want to cram for), however if you find yourself using these features too often, you are probably not fully utilizing the power of spaced repetition.

You can also select "Card Browser", then "Preview" to quickly view all of the cards in your collection.

From the Anki website:

> The main purpose of a simple flashcard program is to allow you to enter some content and then flip through the cards, like you could with paper flashcards.

> People looking for a simple flashcard program to help them study a few cards sometimes stumble across Anki. But Anki doesn't really fit the description of a simple flashcard program. Anki is built to implement spaced repetition, a system of scheduling the next reviews of information right before the information is likely to be forgotten, making learning much more efficient. It happens that flashcards are the best way to study using spaced repetition.

> People who are only looking for the “flashcards” part and not the “spaced repetition” part are likely to be frustrated by Anki. Spaced repetition is fairly simple on its face, but studying with Anki is different from what most people are used to, and the additional complexity will probably be unwelcome at first.

[Read more here](https://faqs.ankiweb.net/anki-is-not-showing-me-all-my-cards.html)

### Is there an auto-sync feature?
Yes, it's disabled by default though so please see the [section in the manual](https://ankidroid.org/docs/manual.html#_ankidroid) about the automatic synchronization preference.

### Why do my cards display incorrectly?
The most common reason for this is an incorrect card [template](https://docs.ankiweb.net/templates/intro.html). This might happen if a user inadvertently edits an existing template, the wrong template is used at the time of card creation, or in rare cases a user's database might get corrupted.

A basic understanding of how Anki works is required to fix this problem, as editing card templates is not particularly beginner friendly. The actual editing is most easily done using Anki Desktop, so please carefully check through [the basics](https://docs.ankiweb.net/getting-started.html) section and the [intro videos](https://docs.ankiweb.net/getting-started.html#videos) in the Anki Desktop manual. If you don't have a computer handy where you can install Anki Desktop, it is also possible to [edit your templates from AnkiDroid](https://docs.ankidroid.org/manual.html#customizingCardLayout), but it might be difficult on a small handheld device.

Note: If you are simply having issues showing foreign characters or images, see the [custom fonts](https://github.com/ankidroid/Anki-Android/wiki/FAQ#instead-of-the-correct-character-to-display-a-square-is-shown-why-is-that) and [media](https://github.com/ankidroid/Anki-Android/wiki/FAQ#why-doesnt-my-sound-or-image-work-on-ankidroid) section instead.

### Why do I get an error about the timezone when I try to sync?
AnkiWeb requires both the time and the timezone to be set correctly in order to synchronize properly. For most users, enabling "Automatic date & time" and "Automatic time zone" in the main Android date & time settings is enough to ensure that sync works correctly.

If you have automatic time & timezone enabled and are still getting an error message like "the time of your device is different than that of the server by xxx sec", it probably means that the timezone definitions on your device are out of date. Updating your device to the latest available version of Android may fix this issue; if not there are two possible solutions:

**Use 3rd party tool to automatically update timezone definitions (root required)**

If you are willing to [root your device](https://duckduckgo.com/?q=why%20root%20your%20phone), you can use this [TimeZone Fixer tool](https://play.google.com/store/apps/details?id=com.force.timezonefixer) which should automatically fix the issue.

**Manually set the time on your device**

If you are unable to update the timezone definitions on your device, you'll have to manually set the time on your device. To do this, go to the main Android date & time settings, and disable automatic date & time as well as automatic timezone. Now manually change the time by the amount specified in the message (e.g. if the message says 3560 seconds, try changing the time by +/- 1hr) and then try syncing again with this new (but incorrect) time. Once syncing is working again with the incorrect time, you can find a timezone which gives you the correct time while still allowing you to sync.

### Do I need Anki Desktop too?
AnkiDroid is designed primarily as a tool for reviewing cards created with Anki Desktop, rather than as a complete replacement for it. As such you will need [Anki Desktop](http://ankisrs.net/) to perform some tasks, especially if you want to perform operations on multiple cards at once, like change the deck, apply tags, etc

See the FAQ on [how to sync Anki Desktop with AnkiDroid](FAQ#how-do-i-make-changes-to-my-collection-with-anki-desktop) if you are unsure how to use Anki Desktop.


### How can I add pictures and sounds to my deck?
See the [Media section](FAQ#media) below.

### How can I use selective study, e.g. to review certain chapters of a textbook?
The easiest way is to organize your material into subdecks using the browser in [Anki Desktop](FAQ#do-i-need-anki-desktop-too). You can create a new subdeck in AnkiDroid by clicking "create deck" then using the syntax "PARENTDECKNAME::NEWSUBDECKNAME", or alternatively create the deck on Anki Desktop and drag and drop it onto an existing deck.

Alternatively, in AnkiDroid you can study cards of only a particular tag by opening a deck, tapping the "custom study" button, and choosing "Limit to particular tags". This will automatically create a new [filtered deck](https://docs.ankiweb.net/filtered-decks.html) with the cards of the tag you specified.

### Changing the study options of a deck changes the options of my other decks?!

Anki has an "[option grouping feature](https://docs.ankiweb.net/deck-options.html#presets)" which allows you to share options between multiple decks, and by default all decks share the same option group. If you want different decks to have different study options, you need to change the option group assigned to each deck by going to the "Group management" section in the deck options.

We realize that this is quite unintuitive for new users, but unfortunately this is currently the way that Anki Desktop works, and consistency with Anki Desktop is a very high priority for AnkiDroid.

### How do I type the answer, not type the answer, hide the correct answer?
See the [AnkiDroid user manual](http://ankidroid.org/manual.html#typeInAnswer)

### My AnkiDroid files are stored on a SD card, how can I point AnkiDroid to them?
External SD cards are not officially supported by AnkiDroid, and we highly recommend using the storage built into your device. If you really must use an external SD card, [this workaround](https://groups.google.com/forum/#!topic/anki-android/Eu7AXSQa6Es) may work for you. Also see [this issue on github](https://github.com/ankidroid/Anki-Android/issues/3106).

### How do I make changes to my collection with Anki Desktop?
See the [AnkiDroid user manual](http://ankidroid.org/manual.html#AnkiDesktop)

### How can I remove unwanted tags from AnkiDroid?
You can remove tags that are not currently in use by any card by running "check database" from the overflow menu in the AnkiDroid deck list. If you want to remove tags that are used by some cards, you'll need to remove the tags from those cards before running check database. See [this forum thread](https://groups.google.com/d/topic/anki-android/Kuu2UFnKZNQ/discussion) for more information on doing that.

### I cannot change preferences / they get reset after some time

This is an Android problem and AnkiDroid needs to be reset. Go to system preferences -> applications -> manager applications -> AnkiDroid and choose "delete data".

### How to use different Anki profiles
On Anki desktop, if several people want to use the same computer (or if one person wants to separate their collection into several groups), they can use different profiles. AnkiDroid doesn't currently officially support using Anki profiles (though it's a [commonly requested feature](https://github.com/ankidroid/Anki-Android/issues/2545)), however you can achieve a similar effect by installing several parallel versions of AnkiDroid besides the normal AnkiDroid and setting a unique collection path in each one. 

Official parallel versions of AnkiDroid are made available from time to time, with most stable release versions having a set of parallel releases attached. You may find them below:

* Latest Stable parallel release: https://github.com/ankidroid/Anki-Android/releases/latest
* Unstable parallel releases: https://github.com/ankidroid/Anki-Android/releases

Note that you need to update these manually and we will not provide any support for these pre-built parallel versions, but they should work well and are in daily use by many.

### Lost my cards
Does it appear like your cards have disappeared? Don't burn your phone yet: AnkiDroid saves regular backups to your device, so you should be able to recover everything in the unlikely event that this occurs. If you know the reason why your cards are gone, please see the [manual](http://ankidroid.org/docs/manual.html#backups) for info on how to restore from a backup. Otherwise you should check below to understand some common reasons why users may mistakenly think that their cards have been 'deleted' by the app:

1) Misunderstanding of how spaced repetition works

Some users that are unfamiliar with how Anki's spaced repetition algorithm works may mistake the fact that the cards stop appearing in the study screen to mean that their cards have been 'deleted' by the app. Before assuming that your cards have disappeared, please open the [card browser](https://ankidroid.org/docs/manual.html#browser), make sure that 'all decks' is selected and confirm there that your cards are really not there. If the cards *are* in fact there, you may like to read about the spaced repetition scheduling algorithm in the [Anki manual](https://docs.ankiweb.net/background.html#spaced-repetition) and [this FAQ](https://github.com/ankidroid/Anki-Android/wiki/FAQ#how-can-i-study-my-cards-exactly-when-i-want-to).

2) User error when using the cloud sync service

Sometimes when using the [AnkiWeb cloud sync service](https://ankidroid.org/docs/manual.html#AnkiDesktop), situations can arise where Anki is unable to automatically resolve conflicts between your local and online collections. In this case AnkiDroid may ask you to manually resolve the conflict by downloading from or uploading to AnkiWeb. If you accidentally pushed the wrong button and lost some cards then you should [restore the previous version from a backup](https://ankidroid.org/docs/manual.html#backups) and refer to the section in the manual about [resolving conflicts](https://ankidroid.org/docs/manual.html#AnkiWebConflicts).

3) Data corruption

In some very rare cases the AnkiDroid database can get corrupted, usually due to some error with the file system, or users trying to use a removable SD card (which is **not** officially supported). In such cases AnkiDroid will guide you through the steps that you can take to restore your data, but if you make a mistake here by choosing the wrong option you can always restore from one of the [automatic backups](https://ankidroid.org/docs/manual.html#backups).

4) Change in device storage configuration

By default, AnkiDroid stores its data in your device's default *user storage area* (the same place where your photos and downloads go). Note that this location is different from where your applications are installed, so uninstalling and reinstalling AnkiDroid will generally **not** have any effect on your flashcard data. In the event that the AnkiDroid directory is changed to a new place without any existing flashcard data, a new empty collection will be created there, which may appear to you as if all of your flashcards have been lost.

While unlikely, it's possible that somehow the storage configuration on your device was changed such that the default storage location mentioned above changed, and that your flashcard data is still remaining in the old location. You may also have inadvertently manually changed the AnkiDroid directory in the past (e.g. to a removable SD card?), which could be causing you problems now.

In any case, if you have multiple partitions in your device, you might like to take a look around with a file explorer to see if you can find two folders in different locations named "AnkiDroid". If you do find a second location, it may have your flashcard data in it, and you can restore one of the backups from there. Note that we strongly recommend **not to** change it, but you can find the current location that AnkiDroid expects to find your data in `AnkiDroid settings > Advanced > AnkiDroid directory`. 

### Help! My collection is corrupted!
Database corruption can occasionally happen for a small minority of users for reasons unknown to us. If this happens to you, we recommend taking the following course of action:

1. Make a backup copy of the AnkiDroid folder on your device ASAP. Copy it to your PC and/or Google Drive so that our support team can still help you if the below steps fail.

1. Choose the "Restore from backup" option from the menu in the main deck list and select the newest backup which has a time stamp before the problem started occurring.

1. If the restore completed successfully, run "check database" and see if that also completes successfully. If so, you are done. If not, try restoring from an even older backup.

If restoring from a backup is not possible, you can try to manually "fix" the database by copying the collection.anki2 file in the AnkiDroid folder to your computer, and following the [instructions in the 
main Anki documentation](https://docs.ankiweb.net/files.html#corrupt-collections).

### How can I copy my decks from an old device to a new device?
**Method 1: Use AnkiWeb cloud sync (recommended)**

Follow the [instructions in the manual](https://ankidroid.org/docs/manual.html#_via_cloud_sync) for syncing existing decks (on your old Android device) into a new AnkiDroid install.

**Method 2: Export > Import**

[Export your collection](https://ankidroid.org/docs/manual.html#exporting) as a .apkg file from your old device, copy it to your new device using any method you like, and then import this file into your new device according to the [importing instructions](https://ankidroid.org/docs/manual.html#importing) in the manual.

### How can I use Zeemote?
While we do not officially support the [Zeemote JS1 Controller](http://zeemote.com/), some users have noted that they could successfully pair AnkiDroid with the Zeemote using a 3rd party app called  [Bluez IME](https://play.google.com/store/apps/details?id=com.hexad.bluezime).

A very old development version of AnkiDroid did once have native support for Zeemote, however it was removed as the libraries were not open source, and therefore incompatible with AnkiDroid's GPL License. There was an effort to add support for Zeemote and other controllers via plugins. Unfortunately at the time it involved some work merging with the new version, which never got done due to time constraints, and now it's slipped even further away.

If someone would like to continue that work:
[Here is the unmerged commit](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fankidroid%2FAnki-Android%2Fcommit%2Ff899cb98f6fb90c1b4d5d48aff786e813adcf237&sa=D&sntz=1&usg=AFQjCNGmi_WBEvhq55r7DGHEwwmTb-JaWA) for the plugin interface for controllers
and [here is the plugin for the Zeemote controller](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Finiju%2FAnkiDroid-Zeemote&sa=D&sntz=1&usg=AFQjCNF8ASmfUyI_oM-1mMq1lhBYbqGfRQ)

### Can I use a hardware controller?
Basic keyboard shortcuts that exist on Anki Desktop should already work with a bluetooth keyboard. It should be possible to use other controllers by using a third party app to remap the controller buttons to keyboard events. See [here](https://github.com/ankidroid/Anki-Android/issues/3600) and [here](https://github.com/ankidroid/Anki-Android/issues/3021#issuecomment-160243369) for more information.

### How do I remove my DeckPicker background?

Delete `deckPickerBackground.png` in the AnkiDroid folder

### Error: copyFileToCache() failed (possibly out of storage space)

Older versions of AnkiDroid do not correctly handle long Unicode file names. Try renaming the file to English and trying again. [#6137](https://github.com/ankidroid/Anki-Android/issues/6137)

# Media

### How can I use media files on AnkiDroid?
The recommended way is to use Anki Desktop, which has a comprehensive media editor function. Please see the [above FAQ](FAQ#how-do-i-make-changes-to-my-collection-with-anki-desktop) on how to edit your collection on Anki Desktop.

Starting from AnkiDroid v2.2, it is also possible to add pictures and sounds to your deck directly from AnkiDroid, by editing a card and tapping the media button on the right of a field. Although the video is a bit outdated, some of the main features of this new media editor are shown in [this youtube video](http://youtu.be/bVh2xEYKvRI).

Note that when you attach media to a card on Anki Desktop, the program puts the media files into the collection.media folder (see [Anki Desktop manual for more info](https://docs.ankiweb.net/media.html#media)). It is therefore necessary to ensure the option "Synchronize audio and images too" is enabled in both Anki and AnkiDroid if using Anki Web.

### How can I add pictures from Google Images?
Since November 2015, Google have disabled their [free image search API](https://developers.google.com/web-search/?csw=1) that we were using. **There is no free replacement API** from Google that we could use, and the paid "custom search" API which they offer is not feasible for us to use in AnkiDroid. Unfortunately there's nothing that we can do about this.

Until we find a better solution, you'll have to manually add the images as following:

0. Open images.google.com in your browser
0. Search for the image that you want to add and open it
0. Long tap on the image and choose save
0. From AnkiDroid add a new image from the gallery and select the image that you just downloaded

Note: you may need to configure your gallery app to show images that you downloaded in addition to your photos.

### After updating my Android version, Image Occlusion is no longer working
Old versions of the [image occlusion plugin](https://ankiweb.net/shared/info/2006541756) for Anki desktop had a [bug](https://github.com/tmbb/image-occlusion-2/pull/12) that generated invalid .svg images. These invalid images were displayed without issue in older versions of Android, however newer versions of Android (or the Android system Webview in particular) are no longer able to display these invalid images.

Please uninstall / re-install the plugin in order to update to the latest version and ensure that new images generated by the plugin are displayed correctly on Android. 

In order to fix existing images, there is a [python script](https://github.com/mrestko/image-occlusion-svg-fix) created by Matt Restko which you can run. Please ensure that you have [python installed](https://www.python.org/downloads/) (version 2.7.x is recommended), and follow the instructions in his github repository. When the script finishes, it should say: 

```
Found m Image Occlusion files
Fixed n files
```

If m and n are both greater than 0 then the script has worked, and it's just a matter of [copying the files to your Android device](https://github.com/ankidroid/Anki-Android/wiki/FAQ#why-doesnt-my-sound-or-image-work-on-ankidroid). Please kindly understand that we cannot directly provide support on the image occlusion add-on or fixing broken svg images.

### I have too many media files and can't copy them all to my device
Unfortunately there is a limitation on the number of files which can be stored in one folder on the FAT filesystem used by default on older Android devices and many removable storage cards. You may notice this if you have many thousand media files in your collection. 

The best solution, if your device supports it and you have an external storage card, is to format your SD card  as ExFAT. You may need to take the SD card out and format it on your PC.

If your device does not support ExFAT, one possible workaround for this problem (requires root access), is to use a 3rd party app capable of mounting a different filesystem (for example from [Paragon](https://play.google.com/store/apps/details?id=com.paragon.mounter)). NTFS and Ext4 formats should also work.

While not officially supported, another possible solution may be to organize your media files into subfolders. Of course it is also necessary to update your notes to include the reference to the subfolder.

### I have many media files and syncing them to my device takes too long

If you have a large number of media files where syncing through AnkiWeb takes too long, it is possible to manually sync the media collection files in AnkiDroid with the following process:

1. Temporarily disable syncing media in AnkiDroid via `Settings` -> `AnkiDroid - General settings` -> `Fetch media on sync`. This is to allow you to open AnkiDroid for later steps without getting stuck downloading the media if you uploaded it to AnkiWeb already
1. Locate your media collection on your phone in `AnkiDroid/collection.media`
1. Transfer the desired media from your other Anki client into the `AnkiDroid/collection.media` folder. You can do this over USB or over SFTP with various software like FileZilla and an Android SFTP application of your choosing
1. After you have transferred all of your files, open up AnkiDroid and in the `...` menu, press `Check media`. This will update AnkiDroid's database with the media you added into `AnkiDroid/collection.media` as manually transferring the files there does not automatically update the database
1. Once completed, you can re-enable `Fetch media on sync` if you don't want to manually manage your media moving forward. Note that keeping this enabled will require that you do a full media sync to AnkiWeb from AnkiDroid unless you do a full media sync from your other Anki client

### Why doesn't my sound or image work on AnkiDroid

#### Shared Decks

If this issue appeared from a shared deck which was loaded into AnkiDroid, then it is a problem with the card/deck that was imported. Please contact the deck author, or edit the note, select "Cards" and remove the reference to the missing files.

#### Syncing

If you're syncing a deck via AnkiWeb Sync:

Please check if the media works correctly on AnkiWeb. 
* If the media does not work on AnkiWeb, then there was a problem with uploading the media. If the upload was from Anki Desktop, please read the Anki Desktop manual, or ask on the [Anki Desktop support site](https://faqs.ankiweb.net/) for help resolving this problem.
* If the media works on AnkiWeb, then
   * Use a file manager (see below) to ensure that the file exists in `AnkiDroid/collection.media`
       * Ensure that `Settings - AnkiDroid - Fetch media on sync` is selected and the media sync fully completed (this will take some time on the first sync)
       * Media sync errors are typically temporary problems with your internet connection, browse to `AnkiDroid/collection.media` and then perform a sync. If more files are added to this folder, then please sync until the sync completes successfully.
       * As a last resort, copy the media files from Anki Desktop's `collection.media` folder.
   * If the file exists in `collection.media` and is still not displaying:
       * Ensure that it is encoded in one of Android's supported codecs (see below).
       * Please [contact us](https://groups.google.com/g/anki-android) if issues still occur.

#### External content

If the files are loaded from the internet over `http`, load them via `https` URLs. If HTTPS is not available, you can automatically convert these links to local files via an Anki Desktop Addon: https://ankiweb.net/shared/info/1293255374

tags: `net::err_CLEARTEXT_NOT_PERMITTED`

### Which file manager should I use?
Most devices using Android 6 and above come with a built-in file explorer (something like: `settings -> storage and memory -> Explore`). If your device does not have a built-in explorer, you can use any file manager that you like, for example see [here](https://www.tomsguide.com/us/pictures-story/518-best-android-file-managers.html) for a list of various recommended file explorers. We personally recommend using a free and open source (FOSS) file manager like [Simple Explorer](http://forum.xda-developers.com/showthread.php?t=2330864).

### But still AnkiDroid does not play my media!

The Android platform has built-in support for the following image formats:
```
JPEG (.jpg), GIF (.gif), PNG (.png) and BMP (.bmp)
```

the following audio formats:
```
3GPP (.3gp), MPEG-4 (.mp4, .m4a), 3GPP (.3gp), MP3 (.mp3), Type 0 and 1 (.mid, .xmf, .mxmf), RTTTL/RTX (.rtttl, .rtx), OTA (.ota), iMelody (.imy), Ogg (.ogg) and WAVE (.wav). 
```

and the following video formats (example video deck can be found [here](https://github.com/ankidroid/Anki-Android/raw/develop/tools/test-decks/video.apkg)):
```
.3gp files with H.263 or MPEG-4 SP codec, .mp4 files with H.263 codec
```

The format of your media file has to be one of these, or be in the list of [Android Core Media Formats](http://developer.android.com/guide/appendix/media-formats.html#core) for your device.

If you have verified that the media files are physically on your device, that they are in one of the supported formats, and that they are playing properly on Anki Desktop, one possibility is that you are using an [unsupported feature](https://docs.ankiweb.net/importing.html#importing-media) of Anki Desktop, where you code a pattern for the path of the file into the template -- i.e. if you have something like `[sound:{{Word}}]` in your template, this will probably not work on AnkiDroid, where it's necessary to explicitly have `[sound:pathtosoundfile]` in the field itself.

If you must use media references to fields, for example if you have a large number of notes and use a specific naming convention based on the content of certain fields, you should use the [find and replace feature](https://docs.ankiweb.net/browsing.html#find-and-replace), or alternatively there is an [add-on available for Anki Desktop](https://github.com/timrae/anki-replaceall) which allows you to batch render an expression such as `[sound:{{Word}}.mp3]` into a new field. Be sure to backup before attempting to use this add-on.

### Instead of the correct character to display, a square is shown. Why is that?

Because, by default, Android does not have complete support of the full Unicode character set so it does not know how to display these characters. The part of Unicode that Android supports depends on the specific device and on where that device is distributed. If you would like to add support for some specific language, see the custom fonts section below.

<!-- Do not modify this heading, linked from AnkiDroid --@@@
### Why do my images need a protocol

Due to technical reasons, loading an image using `src="//"` without specifying `https` is not supported on AnkiDroid. [#6102](https://github.com/ankidroid/Anki-Android/issues/6102)

Please edit the card and add `https`. For example, change:

`<img src="//upload.wikimedia.org/wikipedia/commons/thumb/5/50/6.1_Russian_road_sign.svg/50px-6.1_Russian_road_sign.svg.png" />`

to

`<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/6.1_Russian_road_sign.svg/50px-6.1_Russian_road_sign.svg.png" />`

### Why don't I get notifications?

In the 2.8 version of AnkiDroid the reminder notifications are connected to the widget. In order to receive notifications you have to place the widget in your launcher home screen somewhere. After installing the widget, if you configure reminders in the preferences, you should start receiving notifications.

In the 2.9 version notifications should work with or without the widget. Additionally, there is an option to enable "per deck group" notifications. Unlike the general notifications which will be triggered upon a user-set minimum number of due card, the per-deck notifications are a one-time alarm type notification set at a specific time of day. To enable these notifications:

1. Open the deck list
2. Long-press on the deck you want notifications for
3. Go to Options->Reminders and you can enable/disable this feature as well as set the time for the reminder

Some users have noted [issues](https://github.com/ankidroid/Anki-Android/issues/5535) with notifications on version 2.9. As of version 2.10.2, these issues appear to be resolved. If having issues, be sure to update to the most recent version. 

### How can I use custom fonts?
See the [AnkiDroid manual](http://ankidroid.org/manual.html#customFonts) for the new method of adding fonts.

The [[old method of using custom fonts|AnkiDroid-1.x-custom-fonts]] from AnkiDroid 1.x is no longer officially suppported because it is not robust, however it does generally still work, and users who wish to use it may continue to do so.

### I followed the instructions in the manual but I still can't get my custom font to work
Here are some tips for debugging your custom font issue.

1. Use Android version 4.4+ without any custom ROM for best results
1. Make sure that you are using the latest version of the [Android System Webview](https://play.google.com/store/apps/details?id=com.google.android.webview) (46.x at the time of writing)
1. Use the method recommended in the [manual](http://ankidroid.org/manual.html#customFonts) (**not** the alternative method)
1. Go to AnkiDroid settings > Fonts and ensure that "Default font" is set to "System default", and "Default font applicability" is set to "When no font specified on flashcard"
1. Check that the font shows correctly on both Anki Desktop and AnkiWeb
1. Check that the font file correctly exists in your AnkiDroid/collection.media folder and that it has the same name as the one in your collection.media folder in Anki Desktop (if you have disabled "fetch media on sync" on either client then your font will *not* be automatically copied to AnkiDroid)
1. Some fonts may have the extension .ttf, but are in fact in a different format such as .ttc, which has been found to not work on some devices. We recommend only using official open source fonts, such as Google Noto.
1. Try uninstalling and reinstalling AnkiDroid
1. Try using a different font for testing purposes, especially an official Google font like [Google Noto](https://www.google.com/get/noto/)
1. If you can get Google Noto working, but not your custom font, then it means that your font is not supported by your device. You can try to edit your font to make it compatible using [this trick](https://groups.google.com/d/msg/anki-android/svgWDMukz1s/XQFk0057AFcJ). If that doesn't work, you probably need to use a [different font](https://github.com/ankidroid/Anki-Android/wiki/Freely-distributable-fonts).

If you tried all of the above and still couldn't get it to work, then please post a new issue here or on the [support forum](https://groups.google.com/forum/#!forum/anki-android) including the following information:

0. Your AnkiDroid version, Android version, Android system webview version, phone model number, and details of any modifications that you have made to it
0. A sample deck (.apkg file) exported from Anki Desktop including *one card* that reproduces the issue you're having
0. The name and a link to the font that you are trying to use
0. The result of each step in the above process, preferably with some screenshots

### TTS / Text-to-speech is not speaking!

In AnkiDroid 2.9 we migrated AnkiDroid to the new Android System APIs for text-to-speech. Some users have found that with this change their text to speech is no longer speaking. This is a problem with the general system TTS on the device, not with AnkiDroid

Make sure it is working in general first: System Preferences -> Languages & Input -> Text-to-speech output -> Play (to run a test)

Some users have found that uninstalling updates to the TTS engine can work: System Preferences -> Apps & Notifications -> Google Text-to-speech Engine -> options menu -> Uninstall updates

Some users have found that re-downloading the TTS packages for their language works for them: System Preferences -> System -> Languages & Input -> Text-to-speech output -> Preferred engine settings -> install voice data -> choose the affected voice -> delete it, re-download it

### To use TTS on AnkiDesktop and AnkiDroid
For field ```Front```

```html
{{Front}}

<div id="anki_tts">{{tts en_US voices=Apple_Samantha,Microsoft_Zira speed=1.0:Front}}</div>

<div id="ankidroid_tts" style="display:none;">
    <tts id="tts_tag" service="android" voice="en_US">{{Front}}</tts>
</div>

<script>
 if (document.documentElement.classList.contains("android")) {
       document.getElementById("anki_tts").innerHTML = "";
 } else {
       document.getElementById("ankidroid_tts").innerHTML = "";
 }
</script>
```


### Sync is not working

There are few reasons this can happen.

* Make absolutely sure you do not have firewalls blocking the ports between you and AnkiWeb (or your sync server). Some users in some nations have national firewalls for instance, and they can block the connection
* Make sure you can log in to your AnkiWeb account directly at https://ankiweb.net/account/login
* Try on a network you know is reliable (your home, your office, but not a public wifi point)
* If your counts are off, it may be a timezone problem. In AnkiDroid 2.15, choose Settings -> Advanced -> enable v2 scheduler and enable new timezone support. In Anki Desktop settings, disable "legacy timezone support". Sync and after a day, counts should be in sync again
* If your device is using Android 4.x or 5.x, you must be using a version of AnkiDroid that works well with [AnkiWeb's February requirement to use encryption of TLS1.2 or higher](https://github.com/ankidroid/Anki-Android/issues/5623). Currently AnkiDroid 2.9.2 or newer, or 2.10alpha23 or higher [contains support](https://github.com/ankidroid/Anki-Android/pull/5658). The stable version is generally available as of February 3rd 2020, or you may get the alpha following [the beta testing instructions here](https://docs.ankidroid.org/manual.html#betaTesting). Note that Android 4.0.x (API15) from the year 2011 does not contain support for TLS1.2 at all and can no longer sync with AnkiWeb, though you may be able to use [a custom sync server](https://github.com/tsudoko/anki-sync-server) if you cannot use a newer version of Android.

### How do I create sub-decks or folders?

**AnkiDroid 2.11**: You can long-press a deck and choose 'Create subdeck' from the context menu

**Before Anki 2.11**

AnkiDroid supports sub-decks / folders very well except creating them is a little bit of a trick.

What you do is use a special naming style for the child deck name, like this 'Parent::Child'.

As a specific example, if you have what folders to learn 'English', you would create a deck named 'English', then you could have 'English::Verbs', 'English::Nouns', and so on. And you would see 'Verbs' and 'Nouns' as child decks of the English parent deck.

_search terms: subdeck, sub deck_

# I want Add-Ons in AnkiDroid

We understand AnkiDesktop supports Add-Ons. However, AnkiDroid does not and cannot support Add-Ons in the same way. Mobile operating systems do not let applications download and run code that was not packaged with the application. Neither iOS nor Android allow this, and if you think about the disaster that is desktop security (with viruses and crypto-ransoms etc), you will understand. The only exception is HTML and Javascript, so AnkiDroid is working on support for Javascript Add-Ons. They are still in development but you may find more information on the [AnkiDroid Javscript API here](https://github.com/ankidroid/Anki-Android/wiki/AnkiDroid-Javascript-API).

Some Anki Add-ons can be made using [genanki](https://github.com/kerrickstaley/genanki) and [pyodide](https://github.com/iodide-project/pyodide) for AnkiDroid as web app.
<br>For e.g.
- [image occlusion in browser](https://github.com/infinyte7/image-occlusion-in-browser)
- [ocloze: cloze overlapper in browser](https://github.com/infinyte7/ocloze)

If interested in creating such Add-ons as web app for AnkiDroid then view this.
<br>[Create Addon in browser for Anki](https://github.com/infinyte7/Create-Addon-in-browser-for-Anki)

# Advanced formatting tips
The [formatting wiki page](https://github.com/ankidroid/Anki-Android/wiki/Advanced-formatting) gives examples of how to achieve advanced flashcard formatting such as:

* Center align cards
* Hide replay audio button
* Customize colors in night-mode
* [Remove automatic night mode color inversion](https://github.com/ankidroid/Anki-Android/wiki/Advanced-formatting#customize-night-mode-colors)
* and much more

search terms: _nightmode night-mode, invert, colour_
# Forgotten AnkiWeb Email Instructions

**keywords**: username

## If you're logged in on Anki Desktop

In Anki, your email is listed under `Tools - Preferences - Network`.

## Otherwise

Search all your email accounts for an email from `ankiweb.net`. The query typically looks like `from:ankiweb.net`, but depends on your email provider. If you find an email, then you signed up to AnkiWeb using that email address.


# Other questions

Please refer to the main [Help](http://ankidroid.org/docs/help.html) page.
-->


