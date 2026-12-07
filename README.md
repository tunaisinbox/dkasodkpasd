# 国外アクセス向けの案内ページ(GitHub Pages)

サイト(zetapro)に国外からアクセスがあったとき、自動で飛ばされるページです。
公開するアドレスは `https://syosai.nekobox.jp/gaikoku`(Worker 側の初期設定と同じ)。

```
gaikoku-page/
├─ CNAME                 … 独自ドメイン名(syosai.nekobox.jp)
├─ .nojekyll             … GitHub Pages の変換を切る空ファイル
└─ gaikoku/
    └─ index.html        … 案内ページ本体(日本語+英語)
```

## 公開の手順

1. GitHub で新しいリポジトリを作る(名前は自由。例: `nekobox-syosai`)
2. この中身を、リポジトリの一番上にそのままアップロードする(`CNAME` と `.nojekyll` も忘れずに)
   - `.` から始まるファイルは、Mac だと見えにくいことがあります。見えないときは Finder で `Command + Shift + .` を押すと表示されます
3. リポジトリの「Settings」→「Pages」
   - Source: `Deploy from a branch`、Branch: `main` / `(root)`
   - Custom domain: `syosai.nekobox.jp`(CNAME ファイルがあれば自動で入ります)
4. ドメインの DNS(nekobox.jp を管理している場所)で、次のレコードを足す

   | 種類 | 名前(ホスト) | 値 |
   |---|---|---|
   | CNAME | `syosai` | `GitHubのユーザー名.github.io` |

   Cloudflare で DNS を管理している場合は、プロキシをオフ(グレーの雲)にします。
5. 数分〜しばらく待って、「Enforce HTTPS」にチェックを入れる
6. `https://syosai.nekobox.jp/gaikoku` が開けば完成です

## 文面を変えたいとき

`gaikoku/index.html` の `<section>` の中の文章を書き換えてください。
