# Overview
筑波大学一般学生団体・ゲーム制作サークル Amusement Creators ウェブページのWikiへようこそ。

2019/10/22現在、ウェブページはGithub、NetlifyおよびHugoを利用して動作しています。

# Usage
## 下準備
### Githubのアカウントを設置
次期ウェブサイトを編集するには、Githubのアカウントが必須です。

すでにお持ちであれば問題ありません。

### Gitをインストール
Gitとはバージョン管理ツールです。ディレクトリ内のファイルを任意のタイミングで「セーブ」したり、歴史を分岐させたりすることができます。
[このページ](https://git-scm.com/book/ja/v1/%E4%BD%BF%E3%81%84%E5%A7%8B%E3%82%81%E3%82%8B-Git%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB
)を参考に、Gitをインストールしておきましょう。

#### GitKrakenをインストール
必須ではありませんが、コマンドラインのままGitを使うのはたいてい認知資源の無駄遣いです。GitのGUIツールを使いましょう。

当WikiではGitKrakenを前提に解説します。 [GitKrakenをダウンロード](https://www.gitkraken.com/)

### Hugoをインストール
Hugoは静的サイト生成ツール(Static Site Generator)です。Markdown形式の文書をもとに、静的な(コンテンツとして保存されたHTMLを配信する)ウェブサイトを生成することができます。必ず要るわけではありませんが、これがないとプレビューをしながら記事を書いたり、動作を確認しながらテンプレートを編集したりすることができません。また、コンバートできない原稿を提出してしまうことにも繋がります。

インストールの方法は[こちら](https://gohugo.io/getting-started/installing)を参考にしてください。
HomebrewやChocolatelyといったパッケージ管理ツールを利用したインストールが簡単です。

```bash
# Homebrew, Linuxbrew (macOS, Linux) を使う場合
brew install hugo

# Chocolately (Windows) を使う場合
choco install hugo -confirm 

# Scoop (Windows）を使う場合
scoop install hugo
```

### リポジトリをFork

[リポジトリ](https://github.com/KaiseiYokoyama/AmCrNewWebSitePrototype)をFork(自分用にコピー)してください。

![fork](https://user-images.githubusercontent.com/8509057/69287951-59f42e00-0c3b-11ea-901b-008784b97bcb.png)

### リポジトリをClone

それができたら、**Forkしたリポジトリ**をCloneします。Github上に置かれているサイトの原稿を、手元の(ローカルの、ともいいます)環境にコピーするということです。

![clone](https://user-images.githubusercontent.com/8509057/69288421-e3f0c680-0c3c-11ea-94e4-627a53cd9ec1.png)

```bash
git clone {ForkしたリポジトリのURL}
```

上記のコマンドで、カレントディレクトリにリポジトリがCloneされます。

### サブモジュールをアップデートする

ターミナル上でCloneしたリポジトリのディレクトリに移動して、仕上げのコマンドを打ちましょう。

```bash
git submodule update --init --recursive
```

これでウェブページの生成に用いられている**テーマ**が更新され、(hugoがインストールしてあれば)プレビューが可能な状態になります。

### Hugoのプレビューを起動
```bash
hugo server -DF
```

`-D`オプションでdraft(下書き)状態の記事、`-F`オプションでfuture(未来)に公開される記事の生成がそれぞれ有効化されています。