# Overview
筑波大学一般学生団体・ゲーム制作サークル Amusement Creators ウェブページのWikiへようこそ。

2019/10/22現在、ウェブページはGithub、NetlifyおよびHugoを利用して動作しています。

# Usage
## 下準備
### Githubのアカウントを設置
次期ウェブサイトを編集するには、Githubのアカウントが必須です。

すでにお持ちであれば問題ありません。

### リポジトリをFork
[リポジトリ](https://github.com/KaiseiYokoyama/AmCrNewWebSitePrototype)をFork(自分用にコピー)してください。

### Gitをインストール
Gitとはバージョン管理ツールです。ディレクトリ内のファイルを任意のタイミングで「セーブ」したり、歴史を分岐させたりすることができます。
[このページ](https://git-scm.com/book/ja/v1/%E4%BD%BF%E3%81%84%E5%A7%8B%E3%82%81%E3%82%8B-Git%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB
)を参考に、Gitをインストールしておきましょう。

#### GitKrakenをインストール
必須ではありませんが、コマンドラインのままGitを使うのは認知資源の無駄遣いです。GitのGUIツールを使いましょう。

当Wikiでは[GitKraken](https://www.gitkraken.com/)を前提に解説します。

### Hugoをインストール
Hugoは静的サイト生成ツール(Static Site Generator)です。Markdown形式の文書をもとに、静的な(コンテンツとして保存されたHTMLを配信する)ウェブサイトを生成することができます。必ず要るわけではありませんが、これがないとプレビューをしながら記事を書いたり、動作を確認しながらテンプレートを編集したりすることができません。また、コンバートできない原稿を提出してしまうことにも繋がります。

インストールの方法は[こちら](https://gohugo.io/getting-started/quick-start/)を参考にしてください。macOSをお使いなら、Homebrew(パッケージ管理ツール)を使うと楽です。

```bash
brew install hugo
```

Homebrewを使える状態にしておけば、上記のコマンド一つでHugoのインストールが完了します(Go言語の実行環境などは必要ありません)。

### リポジトリをClone
それができたら、リポジトリをCloneします。Github上に置かれているサイトの原稿を、手元の(ローカルの、ともいいます)環境にコピーするということです。

```bash
git clone {ForkしたリポジトリのURL}
```

上記のコマンドで、カレントディレクトリにリポジトリがCloneされます。

ターミナル上でCloneしたリポジトリのディレクトリに移動して、仕上げのコマンドを打ちましょう。

```bash
git submodule update --init
```

これでウェブページの生成に用いられているテーマが更新され、(hugoがインストールしてあれば)プレビューが可能な状態になります。