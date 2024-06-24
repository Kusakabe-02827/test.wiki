# KIBIT-EYE 環境パラメータ設定手順
## 前提条件
KIBIT-EYEの標準インストールは終わっていて、個別の追加インストールや設定を行う手順を以下に記述する。
今回はコミュケーションサーバーに対して１台の設定を行う。

### ログインできるか確認
http://localhost:4480/#/login
![image](https://github.com/Kusakabe-02827/test/assets/126837024/b98f8f09-d169-40a7-b75d-151e6b06447c)

### 取込み元ディレクトリ共有確認
今回のケースは、コミュニケーションサーバで、監査対象者ファイル取込み元ディレクトリで指定されたディレクトリが該当環境で開くことができるか確認する。
開けない場合は、客先に共有設定をオンにしているか確認を依頼する。

以下の様なフォルダに作業用のファイルが保存されている（場所は客先指定場所）
![image](https://github.com/Kusakabe-02827/test/assets/126837024/57bd1ace-ce47-4e0f-9ae8-8c92181e9e18)

中に保存されている、
「MUTB向け設定一覧_開発環境用.xlsx」と「スコープB_パラメータシート（個別開発）_三菱UFJ信託銀行様ヒアリング用.xlsx」を使用して作業を行う。

### 外部ツール配置（４つ）
監査対象者ファイル連携機能（AuditPersonAccountImportTool.zip）
ログインログアウト履歴出力（ExportLoginHistory.zip）
処理遅延ファイル出力機能（DelayAlertLogFileOutput.zip）
障害アラートファイル出力機能（ErrorAlertLogFileOutput.zip）
![image](https://github.com/Kusakabe-02827/test/assets/126837024/7253e6a7-203c-412b-9fe4-64d98d26fa34)

それぞれ解凍する、Windows標準の解凍ツールは、フォルダが２つネストしてできるバグがあるので、２重にならないように注意する。
![image](https://github.com/Kusakabe-02827/test/assets/126837024/0e2d12e2-4712-4f37-a9db-6ca523b58df2)

これらのファイルを客先の指示に従って移動する。前回の指示は、D:\extarnal_tool\Toolだった
![image](https://github.com/Kusakabe-02827/test/assets/126837024/fe2fda33-4b38-4551-8bc1-9bccd46d27f7)

### 設定値の変更[個別開発機能設定一覧]
![image](https://github.com/Kusakabe-02827/test/assets/126837024/9ba7c5fe-412b-4365-af7a-198b73df0503)
#### KIBIT Eyeデータベース(Litiview)
pgAdmin4 を開く
![image](https://github.com/Kusakabe-02827/test/assets/126837024/d5ef37dd-dc4b-4d7b-896c-534966c819ee)
![image](https://github.com/Kusakabe-02827/test/assets/126837024/494a373f-b390-43f7-8f04-04421b53f911)
databases-litiview-Schemas-Tables-system_propertyを開く

![image](https://github.com/Kusakabe-02827/test/assets/126837024/f6061b2c-0d93-4b7b-bce6-22ce0c7cbe9e)

SELECT property_key, property_value, user_id, delete_flag, created_date, last_update_date
	FROM public.system_property
	where property_key in ('audit_person_file_enable_flag', 'account_and_account_group_edit_enable_flag');
を実行

![image](https://github.com/Kusakabe-02827/test/assets/126837024/fd15d2b5-3458-45a6-87e3-3cf3b0d8a593)
properrty_valueを[個別開発機能設定一覧]の設定値に変更。

![image](https://github.com/Kusakabe-02827/test/assets/126837024/3a492c9b-16cc-467e-a74c-995178aa808e)
databases-litiview-Schemas-Tables-default_meta_typeを開く
![image](https://github.com/Kusakabe-02827/test/assets/126837024/fac256fa-3f8b-4c89-bafd-601ab7809884)
meta_type_id　91から94 を[個別開発機能設定一覧]の設定値に変更。

#### ファイルの取込み先
![image](https://github.com/Kusakabe-02827/test/assets/126837024/28de2cf6-fc68-4c91-8ccb-5c42c4e26ac7)
実際に、対象フォルダ（今回は、\\10.28.105.69\kibt_work\リンクファイル\人事データ\output\SKIBT301）存在しアクセスできるか確認する。
![image](https://github.com/Kusakabe-02827/test/assets/126837024/01fde34f-42b3-4816-ae67-09e87784707e)
D:\extarnal_tool\Tool\AuditPersonAccountImportTool\MUTBAuditPersonAccountImportTool.exe.config（exeのconfigファイル）を開く
![image](https://github.com/Kusakabe-02827/test/assets/126837024/acddf6ad-e83a-4f3f-84a7-f7c9aa982761)
 key="account_dir_path" valueを指定されたディレクトリ名に変更する

#### KIBIT Eyeデータベース(Litiview)
![image](https://github.com/Kusakabe-02827/test/assets/126837024/a47e0bab-0b2a-4d4b-8d50-2cdbfcbfb478)
'v_doc_acc_add_info_scriptname', 'v_mail_audit_addinfo_document_scriptname', 'mail_audit_addinfo_document_flag'のそれぞれの値を設定値に変更する。





