# gitの使い方
## gitとは何か
コンピュータでの作業をしているとき, 過去のバージョンに戻りたいと思ったり, バックアップを取る必要のある（失敗する可能性の高い）挑戦的なことをしたいと思ったことはありませんか？ gitはこれらの要望に応えてくれます. また, GitHubを使えば複数人で行う開発でも変更を比較的容易に統合することができます. 詳しくは[ここ](https://backlog.com/ja/git-tutorial/intro/intro1_1.html)を参照してください.
## GitHubに登録しよう
GitHubに登録していない方は[ここ](https://github.com/join)からGitHubに登録しましょう.
## gitをインストールしよう
gitは**プログラム**です。インストールしていない方はインストールしましょう.
gitがインストールされているか確かめるには,
1. Windowsの場合  
コマンドプロンプトを開き, `git`と入力して`Enter`.
2. Mac/Linuxの場合  
ターミナルを開き, `git`と入力して`Enter`.  
gitがインストールされていない場合は[ここ](https://git-scm.com/book/ja/v2/%E4%BD%BF%E3%81%84%E5%A7%8B%E3%82%81%E3%82%8B-Git%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)に従ってgitをインストールしましょう.   
また, [サルでもわかるGit入門](https://backlog.com/ja/git-tutorial/intro/intro1_1.html)のチュートリアルの初期設定までをやっときましょう. というか全部読んで. 
## リポジトリをForkしよう
この本流となっているプログラムは[LYNCS-Keio/LYNCS-rover](https://github.com/LYNCS-Keio/LYNCS-rover)にありますが、これを直接編集するのは避けるべきです. その代わりに, 自分のGitHubアカウントにそのコピーを作りそれを編集します. これは右上にあるForkボタンによって可能になります. Forkボタンを押すと、あなたのアカウント名/LYNDC-roverというリポジトリが作られるので確認してください. 
## リポジトリをCloneしよう
端末（Windowsはコマンドプロンプト, Mac/Linuxはターミナル）を開き,   
```shell
git clone https://github.com/あなたのアカウント名/LYNCS-rover.git
```
を実行してファイルをクローンしましょう. 
## 開発の流れ
もう書くの疲れたし時間なくなったので[ここ](http://cuaoar.jp/2013/03/github-fork-pull-request.html)を読んでください.   
要するに仕事が終わったら[LYNCS-Keio/LYNCS-rover](https://github.com/LYNCS-Keio/LYNCS-rover)のdevelopブランチにプルリク送ってください.   
何か質問等がありましたら[Issues](https://github.com/LYNCS-Keio/LYNCS-rover/issues)にてIssueを立てて質問してください. 