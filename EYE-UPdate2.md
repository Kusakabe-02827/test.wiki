### 監査条件再適用ボタン非活性化 監査画面の全ページチェックボックス非表示
![image](https://github.com/Kusakabe-02827/test/assets/126837024/9f6b0d3d-ba74-4386-9e1a-413ede54c3eb)
![image](https://github.com/Kusakabe-02827/test/assets/126837024/b9478433-8ebc-419d-91f9-ba189e336082)
![image](https://github.com/Kusakabe-02827/test/assets/126837024/48bf24da-6aad-4fd2-9bf5-76094ae78d41)

![image](https://github.com/Kusakabe-02827/test/assets/126837024/b69dac28-c664-42bf-ab7d-45ccc317c656)
無効化はTRUE なので注意

![image](https://github.com/Kusakabe-02827/test/assets/126837024/49a0e7f1-bb4c-4e44-a605-91ce7fe877e2)
監査条件設定の再適用ボタンが非活性になっていれば適用成功

![image](https://github.com/Kusakabe-02827/test/assets/126837024/bcd1003d-6d52-4db4-b09c-9a99e79fca0a)
監査画面の全ページチェックボタンが無くなっていれば適用成功

## 以上で個別開発の設定完了

### IISの設定確認
![image](https://github.com/Kusakabe-02827/test/assets/126837024/336a5227-7b4a-4efc-98ae-02cf9b431fa4)
IISを起動して、Sires litview を選択して、ActionsからExploreを選択
![image](https://github.com/Kusakabe-02827/test/assets/126837024/e6ea1146-c2ac-46b0-ba49-6748e1160c45)
Web.configを開いて確認。
![image](https://github.com/Kusakabe-02827/test/assets/126837024/4c18be25-64f7-4b52-a663-bf072b50b3a7)

httpRuntime タグの値が以下となっているか確認
```
<httpRuntime maxRequestLength="2097151" waitChangeNotification="2147483647" maxWaitChangeNotification="2147483647" executionTimeout="21600"/>
```

### apache-tomcatのバージョン確認
http://localhost:8080/ で確認
![image](https://github.com/Kusakabe-02827/test/assets/126837024/fbe15864-2d9f-4746-8cc1-73ae1f1d113b)
もしくは404でもtomcatのバージョンは確認できる
![image](https://github.com/Kusakabe-02827/test/assets/126837024/721bcb13-0dda-47ae-bb8a-bc8eb7792c02)
Apache Tomcat/9.0.86の表示を確認する。

#### 脆弱性対応の確認
エクセルシート「Tomcatのhttps通信設定」のシートに従って順に作業を行う
![image](https://github.com/Kusakabe-02827/test/assets/126837024/4046c4b3-05cb-4401-806a-3b5af394db92)

D:\litiview\Tomcat\conf\server.xmlを開く
```
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11AprProtocol"
               maxThreads="150" SSLEnabled="true"
               maxParameterCount="1000"
               keystoreFile="conf/localhost-rsa.jks" keystorePass="changeit"
               clientAuth="false" scheme="https" secure="true" sslEnabledProtocols="TLSv1.2,TLSv1.3" sslProtocol="TLS"
               >
        <UpgradeProtocol className="org.apache.coyote.http2.Http2Protocol" />
        <!-- <SSLHostConfig>
            <Certificate certificateKeyFile="conf/localhost-rsa-key.pem"
                         certificateFile="conf/localhost-rsa-cert.pem"
                         certificateChainFile="conf/localhost-rsa-chain.pem"
                         type="RSA" />
        </SSLHostConfig> -->
    </Connector>
```
書き換える、全角スペースに注意

```
keytool -export -alias localhost -storepass changeit -file D:\litiview\Tomcat\conf\localhost.cer -keystore D:\litiview\Tomcat\conf\localhost-rsa.jks
```

### 確認作業

① 未読のメールをビュワー画面で開き、KIBITハイライトを選択し、KIBITハイライトを確認

![image](https://github.com/Kusakabe-02827/test/assets/126837024/37d57266-c49f-40f1-bec3-df4183285499)

変更後ハイライトされていることを確認する。

![image](https://github.com/Kusakabe-02827/test/assets/126837024/85e39341-f7c1-47a5-87b0-a4352f92b638)


② レビュー画面で高度検索でメールに存在しているキーワードを登録し、検索を実施し、エラー表示がないことを確認

![image](https://github.com/Kusakabe-02827/test/assets/126837024/0b1583e7-4a45-4686-a695-8ddf2cfa719f)

![image](https://github.com/Kusakabe-02827/test/assets/126837024/5e75781f-daed-4a0f-a79d-e94045961310)




