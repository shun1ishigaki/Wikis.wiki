# ProvisioningProfile

<br>

p12ファイルの作成については[こちら](https://github.com/shun1ishigaki/Wikis/wiki/create-p12file)  
<br>
## 1. App ID  
---
ProvisioningProfileを作成する前に、AppIDを作成します。  
AppIDを作成するには、`Apple Develop Center`の**Identifiers**のApp IDsをクリックして、右上にある + ボタンをクリックします。  
![AppID](/uploads/95e3a2ec2dcb570a0c6e70d9ba699788/AppID.png)  
<br>
次の画面でAppIDの設定を行います。情報量が多いので、分割して説明します。  
まずはAppIDの名前を決めます。画像の部分のことです。  
![AppIDNameID](/uploads/1c19b62f8e0ce544b275f7980bb4e31c/AppIDNameID.png)  
<br>
AppIDの名前は`App ID Description`という項目で決めます。名前はいつでも変更できるので、アプリに紐付いた分かりやすい名前をつけましょう。  
![AppIDDescription](/uploads/e593da647e210def51458c1aafdcbb20/AppIDDescription.png)  
<br>
次に`App ID Suffix`の設定です。  
ここでは`Explicit App ID`か`WildCard App ID`のどちらかを選択します。  
![AppIDSuffix](/uploads/3ef8ef923c1f5e69fe0690e7dc150872/AppIDSuffix.png)  
<br>
`Explicit App ID`は、Game CenterやPush Notificationなどのサービスを受けられます。  
しかし、これを設定するには一意のBundleIDを設定しなければならないため、特定のアプリ(BundleID)にだけのApp IDになります。  
`WildCard App ID`は、サービスは受けられないが、BundleIDにワイルドカードが使用できます。  
ワイルドカードを使用すると、複数のアプリ(BundleID)に１つのAppIDを使用できるため、管理が簡単で使い易いメリットがあります。  
*例として、BundleIDがそれぞれ`com.test.primary`と`com.test.secondary`の２つのアプリがある場合  
App IDのBundleIDをcom.test.*とすると、２つのアプリでこのApp IDを使用できるということです。  
<br>
プッシュ通知などのサービスを使いたかったら、`Explicit App ID`で一意にBundleIDを設定する。そうでなく、同じAppIDで複数のアプリをビルドしたかったら`WildCard App ID`で設定するようにしましょう。  
BundleIDが設定できたら、(必要ならば)使いたいサービスを指定してApp IDを作成します。  
<br>
## 2. ProvisioningProfile  
---
App IDが作成できたら、いよいよ最後にProvisioningProfile(以下、プロファイル)を作成します。これで終わりです。  
まずは`Provisioning Profiles`の**All**をクリックして、右上の + ボタンをクリックします。  
![profileposition](/uploads/0c7431bfdc3dd62119a5f894258a2781/profileposition.png)  
<br>
最初に設定するのはプロファイルのタイプです。  
これは、証明書と同じく開発用と商用の２種類から、作成したいプロファイルのタイプを選択します。  
![profiletype](/uploads/1dcdab2fcfa08762945fa16172dc38ca/profiletype.png)  
<br>
次にプロファイルにApp IDを設定します。先ほど作成したApp IDを指定しましょう。  
![selectAppID](/uploads/60c502a09df656833eaaa2a3d4c3e595/selectAppID.png)  
<br>
その後、プロファイルに証明書を設定します。こちらも先ほど作成した証明書を指定します。  
ここに表示される証明書は、App IDの作成がちゃんとできていれば、先ほど作成した証明書だけ表示されるはずですので、迷わなくてすみます。(画像の場合、証明書が３つありますが、新たに証明書から作成した場合は１つだけ表示されますのでご安心を)  
![selectCertificate](/uploads/4abc597ee2c38073b0ad61bafc727d8c/selectCertificate.png)  
<br>
証明書を設定した後は、デバイスを登録します。  
ProvisioningProfileに登録したデバイスのみビルドできるようになるので、必要なデバイスを登録しましょう。  
なお、デバイスはプロファイルを作成した後でも追加/削除できるので、分からなければ登録せずに先へ進んでも大丈夫です。  
![selectdevice](/uploads/5fb69a1b035ce570d57cee6e40d7bc87/selectdevice.png)  
<br>
デバイスを登録し、"continue"をクリックしたらプロファイルが作成されます。  
作成されたプロファイルをダウンロードしましょう。  
プロファイルはこんな感じのやつです。  
![prov](/uploads/2cb8f4640b00f4de7c8637076139f8ae/prov.png)  
<br>
ダウンロードしてきたプロファイルをダブルクリックして起動すれば、xcode内からプロファイルを使用することができるようになります。  
<br>
## 3. 最後に
---
長くなりましたが、iOSアプリのビルドに必要なp12ファイルとProvisioningProfileの作成についてまとめました。   
多少難しいですが、iOSアプリの開発においては必要不可欠なので、是非作成できるようにしてください。