# インストーラ及びアップデータ作成手順

### Gitのリポジトリから、目的のブランチのファイルを取得する
自身のPCや、Sourcetree等からGITHUBにある目的のブランチのファイルを取得し「C:\GitHub\fronteo-bs\KibitEye\sources」のフォルダに配置する。

![image](https://github.com/user-attachments/assets/d89c4d8b-c818-4740-94ab-6614a18968e6)


### コンパイルする。
C:\GitHub\fronteo-bs\KibitEye\sources\application_ea\Build　へ移動

「Publish_KibitEye_Updater_x64_Build.bat」ファイルを実行する
　→GitHubのリリースIssueにリリース日として年月を入力する

### isoファイル作成
「Create_KE_Installer_ISO_work.bat」を実行する
　→インストーラのisoファイルが [C:\create_KE_installer_iso\iso_files] に作成される

### 作成されたインストーラのファイルをKEの名前に変更する
 EMAILAUDITOR_Installer_「実行日」.iso → KIBITEye_Installer_「リリース日」_「バージョン名」.iso

### アップデータのzipファイルを作成
「update_files_ke」フォルダで圧縮先を指定し、zipファイル名をKEの名前に変更する → update_files_ke_「リリース日」_「バージョン名」.zip
C:\create_KE_installer_iso\iso_files 以下に移動する。

