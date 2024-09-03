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

* 右上の「Generate new token」ボタンをクリック

![image](https://github.com/user-attachments/assets/9e52d1d9-b5b0-4723-8e6a-04301e07b090)

* トークンの設定
    トークンの名前を入力します（例：My New Token）。
    トークンの有効期限を設定します（1日、7日、30日、90日、カスタムなど）。
    トークンに必要な権限（スコープ）repoスコープを選択する。
![image](https://github.com/user-attachments/assets/e3a98b31-bef6-4e40-8a4e-2dda336d71ff)

![image](https://github.com/user-attachments/assets/43c11054-47b7-4d16-b2d9-0576d3f9ba61)

「Generate token」ボタンを押下

![image](https://github.com/user-attachments/assets/0a11045b-2e4b-4f07-beff-3bd99c4d159c)

生成されたトークンが表示される。このトークンは一度しか表示されないため、注意のこと。

![image](https://github.com/user-attachments/assets/6b716344-5bc2-4b14-8981-18a754645bf7)

新しいトークンを取得したら、以下のようにリモートURLを設定し直し、トークンを使用して認証する。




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