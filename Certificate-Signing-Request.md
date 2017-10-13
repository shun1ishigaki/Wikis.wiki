# Certificate Signing Request

### 1.Certificate Singing Request(以下、CSR)について
---
　CSRとは、日本語で`証明書署名要求`と呼び、公開鍵証明書を申し込むために申請者から認証局へ送られるメッセージのことである。  
(引用:[証明書署名要求 - Wikipedia](https://www.google.co.jp/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&cad=rja&uact=8&ved=0ahUKEwiy9MPdsPPRAhWMgrwKHbI7C08QFggeMAE&url=https%3A%2F%2Fja.wikipedia.org%2Fwiki%2F%25E8%25A8%25BC%25E6%2598%258E%25E6%259B%25B8%25E7%25BD%25B2%25E5%2590%258D%25E8%25A6%2581%25E6%25B1%2582&usg=AFQjCNFdVv9aiZgsJ-USrhBro0J72lpAhw&sig2=TUM_bmdsx2zMRFWOZMc51A))  
<br>
iOSアプリのビルドには`p12ファイル`と`ProvisioningProfile`(以下、プロビジョニング)の２つのファイルが必要になるのですが  
CSRはp12ファイルを作成するのに必要になります。  
今回のwikiはCSRの作成について備忘録的に書きます。  
<br>
### 2.CSRの作成  
---
　**2-1**. キーチェーンアクセス  
CSRを作成及びiOSのビルドに必要なファイルを作成するときはMacを使用してください。  
もしかしたらWindowsでもCSRとか作成できるかもしれませんが、このWikiはMacで作成することを前提としていますので、Macを使用してください。(てゆうかそもそもMacじゃないとiOSアプリ作れないから杞憂かもしれません)  
CSRはキーチェーンアクセスから作成しますので、まずはキーチェーンアクセスを起動します。  
![aaa](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVRmp4Y0hZc3RmS1U)  
<br>
キーチェーンアクセスの場所はFinderの、  
**アプリケーション** -> **ユーティリティ** -> **キーチェーンアクセス**  
にあります。  
![キーチェーンFinder](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVV25vU3VEUWw5THM)  
<br>
キーチェーンを開いたら、メニューバーから  
**キーチェーンアクセス** -> **証明書アシスタント** -> **認証局に証明書を要求**  
を選択。  
![証明書を要求](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVY3lMZGNKeEIwaVU)  
<br>
証明書アシスタントが開かれます。  
証明書に関する必要な情報を入力します。CAのメールアドレスについては空白のままで大丈夫です。  
要求の処理は`ディスクに保存`で`鍵ペア情報を指定`にチェックを入れましょう。  
![証明書アシスタント-証明書情報](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVNTlJVklrOVZlSUE)  
<br>
続けるを押して任意の場所に保存します。CSRファイルは後々使うので。保存場所は分かりやすい場所にしましょう。  
とりあえずデスクトップに保存します。  
![証明書アシスタント-保存場所](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVWGFnZEROR3Nmd2s)  
<br>
`鍵ペア情報を指定`にチェックを入れている場合、鍵ペア情報を入力する画面が表示されます。  
基本的には画像の通りで構いません。先方からの指定がある場合は変更しましょう。  
![証明書アシスタント-鍵ペア](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVemhqXzVBZXczN0U)  
<br>
続けるを押してCSRの作成が完了します。  
デスクトップにCSRファイルが作成されました。  
![完了](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVUmk4QXJBRGlUTVU)
　![デスクトップに作成](http://drive.google.com/uc?export=view&id=0B1mzDVhT-5rVYVNZX2x3OXZWYTQ)  
<br>
それでは今回作成したCSRファイルを使って、iOSのビルドに必要なp12ファイルを作成しましょう！  
[ここにp12のwiki](https://git.platform.pcp.jp/apps/credentials/wikis/create-p12file)  
↑↑↑↑↑↑↑↑↑↑↑↑  
↑↑↑↑↑↑↑↑↑↑↑↑