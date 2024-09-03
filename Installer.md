# インストーラ及びアップデータ作成手順

### Gitの保存環境へ移動
gitbash でフォルダ移動

```bash
cd /c/GitHub/fronteo-bs/KibitEye/
```

① 「Publish_KibitEye_Updater_x64_Build.bat」ファイルを実行する(※コンパイル)
　→GitHubのリリースIssueにリリース日として年月を入力する
② 「Create_KE_Installer_ISO_work.bat」を実行する
　→インストーラのisoファイルが作成される
③ 作成されたインストーラのファイルをKEの名前に変更する
C:\create_KE_installer_iso\iso_files
L EMAILAUDITOR_Installer_「実行日」.iso
→KIBITEye_Installer_「リリース日」_「バージョン名」.iso
④ アップデータのzipファイルを作成
「update_files_ke」フォルダで圧縮先を指定し、zipファイル名をKEの名前に変更する
C:\create_KE_installer_iso\iso_files
Ｌ update_files_ke_「リリース日」_「バージョン名」.zip