Fish Note / Photo Manager 連携 v32 / v1.2

1. XREA: photo-manager内の index.php, style.css, transfer.js, app.js を既存フォルダへ上書き。config.phpと写真保存領域は変更しない。
2. GitHub: github用ZIP内のファイルをリポジトリ直下へ配置（v29基準のSupabase版）。既存の別バージョンの独自変更は事前バックアップ。
3. fish noteの釣果追加で「Photo Managerから写真を選択」→「写真管理画面を開く」→ログインし写真をチェックして送信→fish noteに戻って取り込む→保存。
写真は一時的にSupabase fish-photos内の自分のUID/pm-import-...jpg に保存し、取り込み成功後削除して通常の画像保存処理へ渡す。元写真は維持。
許可はSupabaseの署名付きアップロードURLで2時間有効。XREA側にSupabaseのログイン情報やFTPパスワードを渡さない。未完了の送信は中止ボタンで削除。アプリを閉じて放置した場合は一時ファイルが残ることがあるため、Storageからpm-import-で始まる古いファイルのみ確認して削除。
既存RLSのUID配下のinsert/select/deleteが必要。RLSを無効化しないこと。実サーバー・実端末での動作は未検証。
Photo Managerを実際に利用する画面で広告を維持する設計。XREA外部APIの呼び出しは追加していない。利用規約適合は運営へ確認すること。

カメラ撮影ボタンはブラウザのcapture属性を使用。Android WebViewでは既存APKがカメラ起動に対応しない場合、ファイル選択画面になる可能性あり。実機未検証。
