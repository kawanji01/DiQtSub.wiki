
## postgresのインストール
`brew install postgresql`

## 文字コードをUTF-8で、DBを初期化

```
# macに初期データが有る場合があるので一度削除
rm -rf /usr/local/var/postgres
initdb /usr/local/var/postgres -E utf8
```



## サーバーの起動の確認

`postgres -D /usr/local/var/postgres`



## PATHを通す

```
vim ~/.bash_profile    
# iで挿入モードに切り替え、ファイルの末尾に以下を追加。
export PGDATA='/usr/local/var/postgres'
# escで挿入モードを終えて、:wqで保存後、以下でファイルを読み込み
source ~/.bash_profile
```

### 以降のPG起動方法

`postgres`

※ 起動できず、`Is another postmaster (PID 45652) running in data directory "/usr/local/var/postgres"?`のようなエラーが表示されたら、
`kill 45652（上記のPID番号）`
でひたすらプロセスを殺して再チャレンジ。

### 参考記事：
[postgresのインストールとセットアップまでの参考記事](https://qiita.com/_daisuke/items/13996621cf51f835494b)

[Railsでpostgresをセットアップするまでの参考記事](https://qiita.com/longtime1116/items/9045717ff8607bed07fe)


# 3, 開発環境のDB作成

## postgresの設定からマイグレーションまで。
```
# postgresのDBを一覧で表示する。
psql -l
# デフォルトのDBであるpostgresにアクセスする
psql postgres
# ロールを確認する
postgres=# \du 
# すると以下のように表示される。
                                     List of roles
  Role name   |                         Attributes                         | Member of 
--------------+------------------------------------------------------------+-----------
 aikawashinji | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
# このRole nameをコピーして、.envのSU_ROLEにペーストする。
SU_ROLE: aikawashinji
　
# DBを作成してマイグレーションする
rails db:create
rails db:migrate RAILS_ENV=development
```
※ ターミナルでrailsコマンドが使えない場合、`source ~/.bash_profile` を実行すれば使えるようになります。<br>
※ もし`psql -l`を実行したときに`connections on Unix domain socket "/tmp/.s.PGSQL.5432"?`といったエラーが出たら、
```
rm -f /usr/local/var/postgres/postmaster.pid
brew services start postgres
```
で解決できるかもしれません。[参考](https://qiita.com/TakuTaku36/items/69e489c4467dd2b7279e)

※ `bash: psql: command not found` が表示されてpsqlコマンドが機能しない場合、PATHが通っていない可能性がある。<br>
[こちら](https://qiita.com/saika_0/items/efc734131c41981c6d06)を参考に解決する。<br>
自分の場合、記事の通りではないが、`brew unlink postgresql && brew link postgresql`で解決できた。

