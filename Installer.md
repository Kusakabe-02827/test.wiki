# インストーラ及びアップデータ作成手順

### Gitの保存環境へ移動
gitbash を起動してフォルダ移動

```bash
cd /c/GitHub/fronteo-bs/KibitEye/
```

インストーラーを作成するブランチへ移動（既に移動済みであれば不要）

```bash
git checkout develop/#758_CMv3.0 # 今回は develop/#758_CMv3.0 ブランチからビルド
```

最新版を取得
```bash
git pull 
```

#### 下記の様なエラーが出た場合
```bash
remote: Repository not found.
fatal: repository 'https://github.com/fronteo-bs/email-auditor.git/' not found

```
パーソナルトークンの有効期限が過ぎたか、別のユーザーの登録なので、パーソナルトークンの再取得と設定を行う。
* GitHubにログイン
![image](https://github.com/user-attachments/assets/73b83444-a301-4ec8-94a9-fc204f42c676)
* 右上のプロフィールアイコンをクリックし、「Settings」を選択
![image](https://github.com/user-attachments/assets/847df45a-3e4c-4414-91ac-c2bfb5832e56)
* 左側のメニューから「Developer settings」を選択
![image](https://github.com/user-attachments/assets/914cf232-a265-4c8c-af85-12c0e531392e)
* 「Personal access tokens」をクリックし、その後「Tokens (classic)」を選択
![image](https://github.com/user-attachments/assets/c6f60f82-a559-4a87-9e0a-c9026d9266f3)

![image](https://github.com/user-attachments/assets/1539cf39-a7c3-4395-a9c8-530292974c77)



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