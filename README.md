# PC Cleaner

[日本語](#日本語) · [Tiếng Việt](#tiếng-việt) · [English](#english)

## 日本語

不要ファイルを自動で削除し、メモリも解放する Windows 用の超軽量ツールです。

- 削除対象: 一時ファイル (Temp, Prefetch)、ブラウザーのキャッシュ (Chrome, Edge, Brave, Firefox)、サムネイルキャッシュ、Windows Update キャッシュ、ごみ箱
- 指定した日数より古いファイルだけを削除します。シンボリックリンクは無視し、パスワードや Cookie には触れません
- RAM 解放: 実行中のプロセスを終了せず、使用メモリのみ回収します。使用率が設定値を超えたときの自動解放にも対応
- 自動クリーンアップ: タスクトレイに常駐し、設定した間隔で実行します (ごみ箱は自動モードでは空にしません)。Windows 起動時の自動実行も設定できます
- 言語: 日本語 / Tiếng Việt (右上のメニューで切替)
- 管理者権限が必要な項目 (Windows Update など) は、権限がない場合はアクセスできないファイルをスキップします

[Releases](../../releases) から `pc-cleaner.exe` をダウンロードして実行してください (インストール不要)。署名されていないため、Windows SmartScreen の警告が表示されることがあります。

## Tiếng Việt

Ứng dụng Windows siêu nhẹ tự động dọn rác và giải phóng RAM.

- Dọn: file tạm (Temp, Prefetch), cache trình duyệt (Chrome, Edge, Brave, Firefox), cache ảnh thu nhỏ, cache Windows Update, thùng rác
- Chỉ xóa file cũ hơn số ngày bạn đặt. Bỏ qua symlink, không đụng tới mật khẩu hay cookie
- Giải phóng RAM: thu hồi bộ nhớ của các tiến trình mà không đóng chúng. Có thể tự chạy khi mức dùng RAM vượt ngưỡng
- Tự động dọn: nằm ở khay hệ thống, chạy theo chu kỳ bạn đặt (chế độ tự động không dọn thùng rác). Có thể khởi động cùng Windows
- Ngôn ngữ: Tiếng Việt / 日本語 (đổi ở menu góc trên bên phải)
- Mục cần quyền admin (như Windows Update) sẽ bỏ qua file không truy cập được nếu thiếu quyền

Tải `pc-cleaner.exe` ở mục [Releases](../../releases) và chạy trực tiếp, không cần cài đặt. File chưa được ký số nên Windows SmartScreen có thể hiện cảnh báo.

## English

A very lightweight Windows tool that automatically cleans junk files and frees up RAM.

- Cleans: temp files (Temp, Prefetch), browser cache (Chrome, Edge, Brave, Firefox), thumbnail cache, Windows Update cache, Recycle Bin
- Only deletes files older than the number of days you set. Symlinks are ignored; passwords and cookies are never touched
- RAM release: reclaims memory from running processes without closing them. Can also run automatically when memory usage passes a threshold
- Automatic cleaning: lives in the system tray and runs on the interval you set (the Recycle Bin is not emptied in automatic mode). Can start with Windows
- Languages: Tiếng Việt / 日本語 (switch in the top-right menu)
- Items that need admin rights (such as Windows Update) skip files they cannot access when run without them

Download `pc-cleaner.exe` from [Releases](../../releases) and run it; no installation needed. The file is unsigned, so Windows SmartScreen may show a warning.
