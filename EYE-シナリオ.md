# 【MUTB】本番境試験シナリオ
## 1-1 	障害アラートファイル作成

![image](https://github.com/user-attachments/assets/e399879b-bf0e-421a-bd61-a452f21af5a8)

 ErrorAlertLogFileOutputを確認

![image](https://github.com/user-attachments/assets/7c33481f-ff56-42d6-8b2a-de8142cc78ca)

コンフィグファイルに指定されているフォルダを開く

![image](https://github.com/user-attachments/assets/98d26b7b-98c4-4152-b286-94ddcbb6a517)

タスクを実行して、正常終了して、かつ、ファイルが作成されないこと確認する

## 1-2 	処理遅延アラートファイル作成

![image](https://github.com/user-attachments/assets/0c547700-2f37-4353-85f8-6f7f707ed2aa)

 DelayAlertLogFileOutputを確認

![image](https://github.com/user-attachments/assets/7c25864d-e271-4033-bb1a-8af012cc6ce4)


コンフィグファイルに指定されているフォルダを開く

![image](https://github.com/user-attachments/assets/693a00c1-e02c-40c4-ab22-2e6efa02f303)

タスクを実行して、正常終了して、かつ、ファイルが作成されないこと確認する

## 2 	再適用ボタンの活性／非活性を確認する。

別途確認手順参照


## 3 	全ページチェックボックスが表示／非表示を確認する。

別途確認手順参照


## 4-1 	ログイン情報がファイルに出力されることの確認

![image](https://github.com/user-attachments/assets/552b3682-d379-42a1-934f-506159669294)

ExportLoginHistoryを確認

![image](https://github.com/user-attachments/assets/0a24422e-9bd0-4dc8-96ef-b45a97073b76)

ログが出力されるフォルダを確認。

![image](https://github.com/user-attachments/assets/c39109d6-a045-4e7f-83dc-433944fa050d)

登録してあるユーザでログインする。
ログイン履歴ツールの起動を待つ（タスクスケジューラを右クリックして起動）

![image](https://github.com/user-attachments/assets/0435ac35-8b55-45b2-b848-0fdc80302297)

ログイン履歴ファイル出力場所に出力されている

![image](https://github.com/user-attachments/assets/63c212de-de18-4069-8fb9-8fc27f92e587)

実行日時のログイン履歴ファイルを確認する

## 4-2 	ログアウト情報がファイルに出力されることの確認	

![image](https://github.com/user-attachments/assets/623faf72-a6eb-4058-a5fe-14cfddebca38)

ログアウトボタンを押下してログアウトする

![image](https://github.com/user-attachments/assets/2ccc678d-1954-4f77-897b-ed145995e987)

ログイン履歴ツールの起動を待つ（タスクスケジューラを右クリックして起動）
ログイン履歴ファイル出力場所に出力されている

![image](https://github.com/user-attachments/assets/4fb84f0b-e64f-40a7-9ee1-d899731d937e)

実行日時のログイン履歴ファイルを確認する

## 4-3 	ログアウト情報がファイルに出力されないことの確認	

![image](https://github.com/user-attachments/assets/eda69554-dcad-4450-975e-42d538fc9983)

登録してあるユーザでログインする。

![image](https://github.com/user-attachments/assets/6efc5ca3-ef95-465b-97bb-60858275a8b8)

×ボタンを押下して画面を閉じる

![image](https://github.com/user-attachments/assets/85d4c54a-c90f-4b8c-95eb-eefbf4a2f48c)

ログイン履歴ツールの起動を待つ（タスクスケジューラを右クリックして起動）

![image](https://github.com/user-attachments/assets/bb26b2a0-3b2a-4003-a948-947b59d69d65)

ログイン履歴ファイル出力場所に出力されている。

![image](https://github.com/user-attachments/assets/48935e0d-1b16-4d07-8a26-dd85f906c8ab)

実行日時のログイン履歴ファイルを確認する。

## 6 	監査対象者ファイル取込

![image](https://github.com/user-attachments/assets/56dc8caa-390e-49f4-b4e5-55a575ba9b43)

ライブラリから次のタスクを無効化する　Lit i View Task Execute Client

![image](https://github.com/user-attachments/assets/89e939b2-e9bb-432a-88fa-de949566e8db)

監査対象者ファイルを配置する（確認する）

![image](https://github.com/user-attachments/assets/abc9de25-467c-4916-ba8f-41fd9ea10c83)

定期取込処理を行う

![image](https://github.com/user-attachments/assets/37b6df69-4cf3-4832-b562-81fda6f679bd)

カスタマイズされた監査対象者情報が登録されていることを確認する。

## 7 	監査対象者ファイル出力

![image](https://github.com/user-attachments/assets/be88fc14-5af1-46e9-b05f-f3fd416f22c8)

![image](https://github.com/user-attachments/assets/f8a07e62-765e-481d-8a79-f3118bf05c15)

## 8 	監査対象者情報振分／表示











