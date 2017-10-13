# p12ファイル
<br>
Certificates Signing Requestについては[こちら](https://github.com/shun1ishigaki/Wikis/wiki/Certificate-Signing-Request)を参考にして下さい。

## 1. p12ファイルについて
---
p12ファイルは、Appleへアクセスするのに必要な証明書です。  
Appleに認められたp12ファイルがないとiOSアプリをApp Storeで公開することができません。  
p12ファイルは`Apple Developer Center`で作成します。
<br>
## 2. Apple Developer Center  
---
ということで`Apple Developer Center`にログインします。[こちら](https://idmsa.apple.com/IDMSWebAuth/login?appIdKey=891bd3417a7776362562d2197f89480a8547b108fd934911bcbea0110d07f757&path=%2Fdownload%2F&rv=1)からどうぞ  
ログインができたら以下の画像のような画面に移ります。この中の**Certificates, Identifiers & Profile**をクリックします。  
![devcenter-account](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVZW50QTEzQjdVWGM)  
<br>
次の画面に移ったら、p12ファイルの作成に入ります。  
<br>
<br>
## 3. Certificates  
---
**3-1**. 証明書のタイプ  
`Apple Developer Center`の**Certificates, Identifiers & Profile**をクリックしたら、**Certificates**の**All**をクリックします。  
![dc-certificates](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVU1d2NnNPWXN6bFk)  
<br>
すると、以上の画像のような画面が表示されますので、右上にある + ボタンをクリックします。  
ここからどのタイプの証明書を作成するか選択します。  
タイプは大まかに"開発用(Development)"と"商用(Production)"の２種類があり、その中に様々な種類があります。  
よく使用するのは、`iOS App Development`、`Apple Push Notification Service SSL`、`App Store and AdHoc`ですかね。  
![add_ios_certificates](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVSHNrSzFuZHlRYlU)  
<br>
`iOS App Development`は開発用のビルドに必要な証明書のタイプです。  
このタイプを選択すると、後述するApp ID作成時にワイルドカードが使えるため、BundleIDが違うアプリに共通で使用することができるようになります。(よく分からなかったら読み飛ばしてね)  
`Apple Push Notification Service SSL`は開発版でプッシュ通知を使いたい場合に作成します。  
`App Store and AdHoc`は商用の証明書になります。これでストアに公開します。  
<br>
今回は開発版の証明書を例にします。  
![iosappdevelopment](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVUUpfSEZITVhmcE0)  
<br>
証明書のタイプを決めたら、最下部にある"continue"をクリックします。  
<br>
**3-2**. CSRの選択  
次は証明書に含めるCSRを選択します。  
証明書のタイプを決めると、以下の画像の画面に移動します。  
![about_create_CSR](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVeTBGSU5ON0JGc1k)  
<br>
この画面はCSRを作成して下さい、という画面です。  
一つ前のWikiでCSRを作成している場合はそのまま"continue"をクリックして下さい。  
もしCSRを作成していなければ、[こちら](https://github.com/shun1ishigaki/Wikis/wiki/Certificate-Signing-Request)を参考に作成して下さい。  
次の画面に進んで作成したCSRをアップロードします。  
![generate_certificate](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVWFRiVVp1WExDRXc)  
<br>
**3-3**. 証明書の作成完了  
CSRを選択して、"continue"をクリックすると証明書が作成されます。  
作成された証明書は移動した画面からダウンロードできるので、しましょう。  
![isready](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVeUk3NzRqVThia2M)  
<br>
ちなみに、この画面は確認画面ではありません。この画面が出てきた時点で証明書が作成されているので、CSRは間違えないように注意しましょう。  
<br>
## 4. p12ファイルの書き出し  
---
`Apple Developer Center`で証明書を作成し、ダウンロードしたら。p12ファイルを作成します。  
ダウンロードしたファイルはこんな感じのヤツです。  
![証明書](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVNHJOeWNkOUg0WTg)  
<br>
これをダブルクリックすると、Macのキーチェーンアクセスに証明書が登録されます。  
登録された証明書を **右クリック** -> **(証明書名)を書き出す** でp12ファイルが作られます。  
![キーチェーンアクセス](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVR2hURF9najR2aEk)  
![書き出す](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVVE92Q2tmRmNsQkE)  
<br>
## 5. 終わりに  
---
これでiOSアプリのビルドに必要なp12ファイルが作成できました。  
次にProvisioningProfileを作成します。  
次のWikiは[こちら](https://git.platform.pcp.jp/apps/credentials/wikis/create-provisioningprofile)からどうぞ。  
↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑  
↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑