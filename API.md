# メニューおよびファイルの権限API

## ファイル権限設定API
| METHOD | url                                            | 備考
|:------:|:-----------------------------------------------|-----------
| POST   | /api/v1/authority_files/files                  | 選択したファイルへのactions
| GET    | /api/v1/role_files/                            | 一覧
| POST   | /api/v1/role_files/                            | 作成
| GET    | /api/v1/role_files/:role_id                    | 詳細
| DELETE | /api/v1/role_files/:role_id                    | 削除
| PATCH  | /api/v1/role_files/:role_id/name               | 名前変更
| PATCH  | /api/v1/role_files/:role_id/description        | 備考変更
| PATCH  | /api/v1/role_files/:role_id/actions/:action_id | action追加
| DELETE | /api/v1/role_files/:role_id/actions/:action_id | action削除


/api/v1/authority_files

## メニュー権限設定API

| METHOD | url                                            | 備考
|:------:|:-----------------------------------------------|-----------
| GET    | /api/v1/authority_menus/                       | ログインユーザのメニュー一覧
| GET    | /api/v1/role_menus/                            | 一覧
| POST   | /api/v1/role_menus/                            | 作成
| GET    | /api/v1/role_menus/:role_id                    | 詳細
| DELETE | /api/v1/role_menus/:role_id                    | 削除
| PATCH  | /api/v1/role_menus/:role_id/name               | 名前変更
| PATCH  | /api/v1/role_menus/:role_id/description        | 備考変更
| PATCH  | /api/v1/role_menus/:role_id/menus/:menu_id     | menu追加
| DELETE | /api/v1/role_menus/:role_id/menus/:menu_id     | menu削除




# お知らせAPI

| METHOD | url | 備考
|-|-|-|
|GET|/api/v1/notifications/all|一覧（全ユーザー）
|POST|/api/v1/notifications|お知らせ登録
|GET|/api/v1/notifications|一覧（指定したユーザー）
|GET|/api/v1/notifications/:user_id/count|件数
|PATCH|/api/v1/notifications/:user_id/toggle|既読/未読の切り替え
|PATCH|/api/v1/notifications/read|既読
|PATCH|/api/v1/notifications/unread|未読

## 送信する値

### 登録

[POST]/api/v1/notifications
``` javascript
{
	notifications:{
		title: "お知らせのタイトル",
		body: "お知らせの本文",
		users: [ "59fae4ca9b041cc381e5ff05", "59fae4ca9b041cc381e5ff04" ] // userの_idの配列
	}
}
```

### 既読/未読の切り替え

[PATCH]/api/v1/notifications/:user_id/toggle
```javascript
{
  notifications:[ "5a01621e70f6621ffd9b1bbc","5a01622270f6621ffd9b1bbd" ] // informationsの_idの配列
}
```

# ファイル検索API

| METHOD | url | 備考
|-|-|-|
|GET| /api/v1/files | queryで取得条件を指定<br> page: 数字<br>dir_id: ディレクトリのID<br>sort: ソート対象のID<br>order:文字列 "asc" or "desc"<br>例：/api/v1/files?page=1&sort=5a31c48b4f846a7b38dad3a6&order=desc
|GET| /api/v1/files/search |queryで取得条件を指定<br>**q:検索文字列**<br>  page: 数字<br>dir_id: ディレクトリのID<br> sort: ソート対象のID<br>order:文字列 "asc" or "desc"<br>例: /api/v1/files/search?q=value&page=0&sort=5a31c48b4f846a7b38dad3a6&order=desc
|POST| /api/v1/files/search_detail | JSON形式で検索条件をPOST（下記参照）

## 詳細検索　/api/v1/files/search_detail の検索条件
``` json
{
	// 基本は 検索アイテムID: 条件 の形で指定する
	"5a31c48b4f846a7b38dad3ac":"value",
 	"5a31c48b4f846a7b38dad3a6":{	// 範囲検索は、より大きい(lt)とより小さい(gt)を指定
		"lt":"2017-12-30T15:00:00.000Z",
		"gt":"2017-11-30T15:00:00.000Z"
	},
	// 以下はソートおよびページネーション
	"page":0,	// number
	"sort":"5a31c48b4f846a7b38dad3a6",	// ソート対象のIDを指定
	"order":"desc"	// "asc" or "desc"
}
```

# Elasticsearchの再インデックス
| METHOD | url | 備考
|-|-|-|
|POST| /api/v1/elasticsearch/reindex | {"_id":[ file._id, ..... ]}

# ダウンロードファイル名の設定

| METHOD | url | 備考
|-|-|-|
|POST| /api/v1/download_info/ |
|PUT| /api/v1/download_info/\:downloadinfo_id/update | valueのみ更新
|GET| /api/v1/download_info/\:downloadinfo_type" |

## POST形式
``` json
{
	"downloadinfo":{
		"tenant_id": "5a617ca2d5f6bf490a7838af",
		"type": "file",	// string ダウンロードの種類を指定。現在はfile(ファイルダウンロード)のみ
		"value": "{5a617ca2d5f6bf490a7838bb}{5a617ca2d5f6bf490a7838b6:YYYYMMDDHHmmss}{extension}"	// string ファイル名のフォーマット。詳細は下記を参照
	}
}
```
### ファイル名のフォーマットについて
* string形式で指定する。
* {} で囲まれた部分がfile.metainfosの情報に置換される。
* file.metainfosは_idを指定する。
* 日付形式のものに限り、{5a617ca2d5f6bf490a7838b6:YYYYMMDDHHmmss}のように日付のフォーマットを指定できる。
* 日付のフォーマットはmoment.jsの指定方法 ([link](https://momentjs.com/docs/#/parsing/string-format/)) に従う
