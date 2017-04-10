## ブログ更新手順

1. git fetch & git mergeで最新のレポジトリをもってくる（もしくはgit clone）
1. postにRmarkdownで記事を書く。ヘッダなどテンプレートについては他記事を参考に。
1. blogdown::servesite()で確認
1. publicの.githubignore以外をdocsに移す
1. git add
1. git commit -m "更新"
1. git push -u origin master
