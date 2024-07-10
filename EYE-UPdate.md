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

## 外部ツール配置（４つ）
- 監査対象者ファイル連携機能（AuditPersonAccountImportTool.zip）
- ログインログアウト履歴出力（ExportLoginHistory.zip）
- 処理遅延ファイル出力機能（DelayAlertLogFileOutput.zip）
- 障害アラートファイル出力機能（ErrorAlertLogFileOutput.zip）

![image](https://github.com/Kusakabe-02827/test/assets/126837024/7253e6a7-203c-412b-9fe4-64d98d26fa34)


![image](https://github.com/Kusakabe-02827/test/assets/126837024/0e2d12e2-4712-4f37-a9db-6ca523b58df2)
それぞれ解凍する、Windows標準の解凍ツールは、フォルダが２つネストしてできるバグがあるので、２重にならないように注意する。


![image](https://github.com/Kusakabe-02827/test/assets/126837024/fe2fda33-4b38-4551-8bc1-9bccd46d27f7)
これらのファイルを客先の指示に従って移動する。前回の指示は、D:\extarnal_tool\Toolだった


## 設定値の変更[個別開発機能設定一覧]
![image](https://github.com/Kusakabe-02827/test/assets/126837024/f2a99a16-21d5-42aa-81ef-c6a79a31daa8)

### 監査対象者ファイル連携機能（AuditPersonAccountImportTool）
#### KIBIT Eyeデータベース(Litiview)

![image](https://github.com/Kusakabe-02827/test/assets/126837024/d5ef37dd-dc4b-4d7b-896c-534966c819ee)
pgAdmin4 を開く

![image](https://github.com/Kusakabe-02827/test/assets/126837024/494a373f-b390-43f7-8f04-04421b53f911)
databases-litiview-Schemas-Tables-system_propertyを開く

![image](https://github.com/Kusakabe-02827/test/assets/126837024/f6061b2c-0d93-4b7b-bce6-22ce0c7cbe9e)

```
SELECT property_key, property_value, user_id, delete_flag, created_date, last_update_date
	FROM public.system_property
	where property_key in ('audit_person_file_enable_flag', 'account_and_account_group_edit_enable_flag');
```
を実行

![image](https://github.com/Kusakabe-02827/test/assets/126837024/fd15d2b5-3458-45a6-87e3-3cf3b0d8a593)
properrty_valueを[個別開発機能設定一覧]の設定値に変更。

![image](https://github.com/Kusakabe-02827/test/assets/126837024/3a492c9b-16cc-467e-a74c-995178aa808e)
databases-litiview-Schemas-Tables-default_meta_typeを開く

![image](https://github.com/Kusakabe-02827/test/assets/126837024/fac256fa-3f8b-4c89-bafd-601ab7809884)
meta_type_id　91から94 を[個別開発機能設定一覧]の設定値に変更。

#### ファイルの取込み元
![image](https://github.com/Kusakabe-02827/test/assets/126837024/28de2cf6-fc68-4c91-8ccb-5c42c4e26ac7)

実際に、対象フォルダ（今回は、\\10.28.105.69\kibt_work\リンクファイル\人事データ\output\SKIBT301）存在しアクセスできるか確認する。

![image](https://github.com/Kusakabe-02827/test/assets/126837024/01fde34f-42b3-4816-ae67-09e87784707e)

D:\extarnal_tool\Tool\AuditPersonAccountImportTool\MUTBAuditPersonAccountImportTool.exe.config（exeのconfigファイル）を開く

![image](https://github.com/Kusakabe-02827/test/assets/126837024/acddf6ad-e83a-4f3f-84a7-f7c9aa982761)

 key="account_dir_path" valueを指定されたディレクトリ名に変更する

#### KIBIT Eyeデータベース(Litiview)
![image](https://github.com/Kusakabe-02827/test/assets/126837024/a47e0bab-0b2a-4d4b-8d50-2cdbfcbfb478)

'v_doc_acc_add_info_scriptname', 'v_mail_audit_addinfo_document_scriptname', 'mail_audit_addinfo_document_flag'のそれぞれの値を設定値に変更する。

#### タスクスケジューラの設定
![image](https://github.com/Kusakabe-02827/test/assets/126837024/43ac3d5d-207c-4893-bf6d-e9ed28021137)

指示された実行スケジュールにしたがって設定する。

![image](https://github.com/Kusakabe-02827/test/assets/126837024/6f6f6b94-e84f-481e-bfe8-fe0dd554b510)

タスクスケジューラを開く

![image](https://github.com/Kusakabe-02827/test/assets/126837024/765e7287-3ace-4513-b214-5b82dd30b474)

![image](https://github.com/Kusakabe-02827/test/assets/126837024/dd3d66ae-f048-4324-bc85-01e7baf9f4c2)


タスク名はTask Schedule for Lit i View +　機能ファイル名

![image](https://github.com/Kusakabe-02827/test/assets/126837024/3cc5cf32-253a-4fe8-8147-0e736cc054a7)

トリガー（発効時間）を設定する。

![image](https://github.com/Kusakabe-02827/test/assets/126837024/6f3b100a-3341-45f7-8a8f-1c36b984fde9)

アクション、実行するファイルを指定する。
OKを押して設定する

#### 設定結果を確認
![image](https://github.com/Kusakabe-02827/test/assets/126837024/6958966c-9986-4e7c-9c4e-e2fc1d974c7b)
「課」になっているのを確認

![image](https://github.com/Kusakabe-02827/test/assets/126837024/6cfd4e73-16d2-4c00-bbd6-0914540dfced)

監査対象者ファイルの項目が追加されているのを確認

![image](https://github.com/Kusakabe-02827/test/assets/126837024/ce89b9b4-bf55-4cb7-b80b-a54398876dc4)

監査対象者ファイル(入替)の項目が追加されているのを確認

### ログインログアウト履歴出力（ExportLoginHistory）
![image](https://github.com/Kusakabe-02827/test/assets/126837024/1f1a8a55-0b3b-46e1-8db3-193564dd41d7)



#### configファイルの設定
![image](https://github.com/Kusakabe-02827/test/assets/126837024/e4a19d74-5839-41be-9da7-1df4f2fc9160)
ExportLoginHistory.configを編集

![image](https://github.com/Kusakabe-02827/test/assets/126837024/1852e91c-a3b5-410d-84ca-5e4d2def99f5)
err_alert_file_pathは、障害アラートファイル出力パラメーター(お客様記入)シートの障害アラートファイル出力フォルダを指定する。

![image](https://github.com/Kusakabe-02827/test/assets/126837024/909271cb-8741-403d-8504-6f35b4223a20)


#### タスクスケジューラの設定

![image](https://github.com/Kusakabe-02827/test/assets/126837024/6e05e2d1-d4e9-4016-ae86-cb274f10e8fa)

タスク名はTask Schedule for Lit i View +　機能ファイル名

![image](https://github.com/Kusakabe-02827/test/assets/126837024/9abfebe8-46a0-4597-ab63-c30dc80eec52)


![image](https://github.com/Kusakabe-02827/test/assets/126837024/d707db97-1db1-4811-af00-d54499d9e0d8)

トリガー（発効時間）を設定する。 

![image](https://github.com/Kusakabe-02827/test/assets/126837024/d1ab71cc-2b06-4755-9ab0-3206e1fd71b5)

アクション、実行するファイルを指定する。 OKを押して設定する


![image](https://github.com/Kusakabe-02827/test/assets/126837024/79da06a2-39c3-4490-958a-76fda6ca9b4d)

第1引数に、出力フォルダ名。第2引数に保持期間を設定する
```
C:\ACCESS_LOG\LogonLogoff 60
```	

![image](https://github.com/Kusakabe-02827/test/assets/126837024/cd38e13d-fdfe-4251-b9d8-132b6e355e1c)


![image](https://github.com/Kusakabe-02827/test/assets/126837024/cc79c63d-bcbc-49eb-b08c-5baaa787644e)

設定後画面でも確認する			


### 処理遅延ファイル出力機能（DelayAlertLogFileOutput）
![image](https://github.com/Kusakabe-02827/test/assets/126837024/60f1cff1-5b93-4bc9-9248-54c89f276465)
![image](https://github.com/Kusakabe-02827/test/assets/126837024/9dbe0b0c-5a67-4413-be8f-226e62ae1541)

#### 解凍フォルダの確認
![image](https://github.com/Kusakabe-02827/test/assets/126837024/c361268f-a72d-45f0-8aed-b0befcd18f28)

実行ファイルの直上が今回は「Release」になっている、このようなケースは正しいフォルダ名「DelayAlertLogFileOutput」に直してから、客先指定フォルダに移動する。

#### コンフィグファイル修正
![image](https://github.com/Kusakabe-02827/test/assets/126837024/4a96417e-e3cc-4aa6-8d6a-393d485d2ef5)

![image](https://github.com/Kusakabe-02827/test/assets/126837024/d6e567e3-594b-47e3-be3f-b292a308ce42)

[個別開発機能設定一覧]シートに従って修正する

![image](https://github.com/Kusakabe-02827/test/assets/126837024/2760fb1a-b84f-47be-998b-efe1ecf5131d)
コミュニケーションサーバの遅延エラーコード（key="delay_alert_err_code" ）は 4 、記述を確認し違っていたら変更する。

#### KIBIT Eyeデータベース(Litiview)
![image](https://github.com/Kusakabe-02827/test/assets/126837024/99007843-85f3-4589-b21b-8603ea1e0299)
![image](https://github.com/Kusakabe-02827/test/assets/126837024/817fd374-6099-4196-a30a-af8ee76b59e6)

```
SELECT property_key, property_value, user_id, delete_flag, created_date, last_update_date
	FROM public.system_property
	where property_key in ('audit_ai_rotate_interval');
```
を実行, audit_ai_rotate_intervalの値を、処理遅延アラートファイル出力パラメーター(お客様記入)シートの■ローテート間隔に従って修正する。


#### タスクスケジューラの設定

![image](https://github.com/Kusakabe-02827/test/assets/126837024/81478424-f300-4f60-a268-13285085043d)

タスク名はTask Schedule for Lit i View +　機能ファイル名

![image](https://github.com/Kusakabe-02827/test/assets/126837024/0cfc37a7-efb9-43b5-9894-aa977305b239)

実行間隔は１日時刻は07：00

![image](https://github.com/Kusakabe-02827/test/assets/126837024/675b5334-cd5a-4397-a066-979e54df2076)

アクションは実行ファイルを選択、引数は無し

### 障害アラートファイル出力機能（ErrorAlertLogFileOutput）
![image](https://github.com/Kusakabe-02827/test/assets/126837024/b9edd670-949a-4ea4-b9cc-c6880576aaf5)
![image](https://github.com/Kusakabe-02827/test/assets/126837024/e4a20c78-3081-4caf-91a5-c142f628ba06)

#### configファイルの設定
![image](https://github.com/Kusakabe-02827/test/assets/126837024/2bc61c06-ebbb-439c-b762-716336fb785e)
D:\extarnal_tool\Tool\ErrorAlertLogFileOutput\ErrorAlertMail.exe.config を開く

![image](https://github.com/Kusakabe-02827/test/assets/126837024/917b67e1-7ddd-488c-8a33-fb498b163050)

手動取り込みにセットすること ??（シート:サーバ単位の設定値(個別機能)/サーバ種別を参照　とあるがどちらを優先？）
```
    <!-- サーバ種別(0=処理サーバ、1=集約サーバ、2=手動取り込みサーバ) -->
    <add key="server_kind" value="2" />
```
[個別開発機能設定一覧]シートを参照して記述する。

![image](https://github.com/Kusakabe-02827/test/assets/126837024/d72ff77e-187e-444f-b549-dca23c6c39fe)
error_code_communication.config を開いて確認する。

![image](https://github.com/Kusakabe-02827/test/assets/126837024/a011094c-5420-4838-9922-b0663201ca34)

定期取込処理と人情報取込処理（＝人情報取込処理）の値を確認してセットする。
![image](https://github.com/Kusakabe-02827/test/assets/126837024/3ae30f30-bd79-40b2-af80-04c9882eeb17)

#### KIBIT Eyeデータベース(Litiview)
「audit_ai_rotate_interval」は、ＤＢのなかで、処理遅延ファイル出力機能と同値なので、修正済み

#### タスクスケジューラの設定

![image](https://github.com/Kusakabe-02827/test/assets/126837024/70fb7d6c-6bec-4421-b896-bec260fe83b0)

タスク名はTask Schedule for Lit i View +　機能ファイル名

![image](https://github.com/Kusakabe-02827/test/assets/126837024/b218c542-1cdd-46f7-be9f-12749605fc07)

実行間隔は１日時刻は07：00

![image](https://github.com/Kusakabe-02827/test/assets/126837024/ccafbc1c-ee81-4b31-a95d-944174068bc9)
D:\extarnal_tool\Tool\ErrorAlertLogFileOutput\ErrorAlertMail.exe ファイルを選択


### 監査条件再適用ボタン非活性化 監査画面の全ページチェックボックス表示非表示
![image](https://github.com/Kusakabe-02827/test/assets/126837024/f176c002-b9c3-4246-a5d4-a65efd539ef5)

```
SELECT property_key, property_value, user_id, delete_flag, created_date, last_update_date
	FROM public.system_property where property_key in ('refilter_inactive_flag', 'audit_list_all_page_button_inactive_flag')
```

![image](https://github.com/Kusakabe-02827/test/assets/126837024/43a5b860-81cf-468d-9e22-e3b6a2c5545c)


#### 監査条件再適用ボタン非活性化
![image](https://github.com/Kusakabe-02827/test/assets/126837024/5d9ea73d-133e-49ad-b71e-65a2083c9332)

「非活性化」を有効なのでここではTRUE

#### 動作確認
![image](https://github.com/Kusakabe-02827/test/assets/126837024/3eda1510-53d7-4c9e-b876-eb585cd5fd11)

KIBIT-EYE画面上で、「監査条件設定」押下後、表示されるリストの「再適用」のカラムのボタンが押下できないようになっていることを確認。

#### 全ページチェックボックス非表示
![image](https://github.com/Kusakabe-02827/test/assets/126837024/ba276802-ab28-4f2d-a948-cc4d895f621d)

「非表示」を有効なのでここではTRUE

#### 動作確認

![image](https://github.com/Kusakabe-02827/test/assets/126837024/78dba026-fdc1-49f9-87bf-1a5d9843d5bb)

「全ページ」のチェックボックスが無くなっていることを確認





