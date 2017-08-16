# コマンド
* /land start  第一地点設定
* /land end  第二地点設定
* /land buy  選択した土地を購入
* /land sell [id]  選択したidの土地を売却(未実装)
* /land info  今立っている地点の土地の情報を確認
* /land invite [id] [name]  idの土地をnameの人と共有
* /land help  ヘルプ**※(IO処理のため別スレッドで処理)**
### OPコマンド(未実装)
* /land set [landprice/landsize]  landpriceで土地価格、landSizeで購入制限をそれぞれ設定します。
* /land deleteworldprotection [ワールド名]  ワールド名で指定したワールドが編集禁止の場合、可能にします。
* /land addworldprotection [ワールド名]  ワールド名で指定したワールドを編集禁止にします。

# Help.txtの書式
### タグ
* ::opタグ
これをつけるとこのタグ以降はopのみに送信されます。
* ::allタグ
これをつけるとこのタグ以降は全員に送信されます。
### コメントアウト
文頭に##をつけるとその行は送信されません。

# Config.yml
* landPrice 1ブロック当たりの土地価格
* landSize 購入できる土地の広さの制限(-1で無制限)
* worldProtection 編集不可能なワールド名の登録
* landId 触らないでください。土地のIDが保存されています。

# Message.yml
送信するテキストメッセージをここで定義しています。

# 起動
MoneySAPIが存在しない場合は起動しません。