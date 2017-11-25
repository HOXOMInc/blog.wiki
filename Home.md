## ブログ更新手順

1. git fetch & git mergeで最新のレポジトリをもってくる（もしくはgit clone）
1. content/post にRmarkdownで記事を書く。ヘッダなどテンプレートについては他記事を参考に。
1. RStudio等でトップディレクトリに移動し、`blogdown::serve_site()`でページ生成、内容を確認。
1. そのままだとパスがおかしくなっているので`blogdown::hugo_build()`でページを生成しなおす。
1. git add docs以下
1. git commit -m "更新"
1. git push -u origin master
