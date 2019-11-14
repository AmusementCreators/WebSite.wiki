https://github.com/AmusementCreators/WebSite のみならず、すべてのリポジトリは、フォークした時点のものが自分のアカウントに残ります。必要に応じて、ForkしたGithubのリポジトリ(および、ローカルのリポジトリ)を更新する必要があります。



ここでは、GitKrakenを利用した方法を紹介します。

# 手順

## Remoteを追加する

<img src="https://user-images.githubusercontent.com/8509057/68257765-b3732f00-0077-11ea-90f1-bbb90dbd7804.png" alt="add remote" style="zoom:50%;" />

リモート(Github上のリポジトリ)を追加登録します。`Add Remote`ボタンを押し, `Name`(任意の文字列)と`Pull URL`を設定してください。`Push URL`は勝手に登録されます。設定が済んだら、大きい方の`Add Remote`ボタンを押してください。

## Fast-forward する(ローカルのリポジトリを更新)

![fast-forward](https://user-images.githubusercontent.com/8509057/68258017-ac98ec00-0078-11ea-9542-cf004d9c84b4.png)

最新の(`AmusementCreators/Website`への)コミットを右クリックして、`Fast-forward master to AmusementCreators/master`を選択してください。

![ff result](https://user-images.githubusercontent.com/8509057/68258125-0ef1ec80-0079-11ea-820c-c939b442086e.png)

ローカルの`master`が移動すると思います。

## Push

(`自分のユーザー名/WebSite`に対して)Pushしてください。最終的には、次の状態になるはずです。

![pushed](https://user-images.githubusercontent.com/8509057/68258226-7019c000-0079-11ea-8aa9-4484cf4794f2.png)