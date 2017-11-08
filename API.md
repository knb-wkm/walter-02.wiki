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
|GET|/api/v1/notifications|一覧（全ユーザー）
|POST|/api/v1/notifications|お知らせ登録
|GET|/api/v1/notifications/:user_id|一覧（指定したユーザー）
|GET|/api/v1/notifications/:user_id/count|件数
|PATCH|/api/v1/notifications/:user_id/toggle|既読/未読の切り替え
|PATCH|/api/v1/notifications/:user_id/read|既読
|PATCH|/api/v1/notifications/:user_id/unread|未読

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