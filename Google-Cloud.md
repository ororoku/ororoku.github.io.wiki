# GCSのbucketからBQのテーブルへのload時にBad Requestエラー
2025/04/03

**エラー概要**
- 発生状況　
  - タイトルの通り。gcloud storage lsなどは通る
- エラーメッセージ 
  - `google.auth.exceptions.RefreshError`

**解決方法** 
- gcloudコマンドが通る場合でも、GCSからBQへのloadをする場合はブラウザを介したログインが必要になる
  - `gcloud auth application-default login`
- 参考情報
  - `~/.config/gcloud/application_default_credentials.json` で認証情報を確認
  - `gcloud auth application-default revoke` でリセット