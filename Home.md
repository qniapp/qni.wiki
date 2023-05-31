## 必要なもの

PostgreSQL を `brew` でインストールしておいてください。Qni の DB として使います。

- postgresql
- libpq

Ruby 2.7.4 をインストールしておいてください。`rbenv` を使うのがおすすめです。


## Git レポジトリを clone

```
git clone https://github.com/qniapp/qni.git
```


## 必要な npm のインストール

```
cd qni
yarn
```

yarn コマンドは npm でインストールしておいてください。


## Qni ライブラリのビルド

```
yarn build
```


## Qni の起動

Qni 本体は `apps/www` にあります。Qni の開発は主にこのディレクトリで行います。

```
cd apps/www
```

必要な gem のインストール

```
bundle
```

データベースのセットアップ

```
rake db:create
rake db:migrate
```

## Qni をローカルで起動

以下のコマンドで `localhost:3000` に Qni が起動します。

```
yarn dev
```
