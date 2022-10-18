# 開発
## Commit message
- https://www.conventionalcommits.org/ja/v1.0.0-beta.4/

## Httpsでの開発
_デバイスの姿勢情報を取得するAPIがhttps環境下でないと動作しないため、httpsで開発サーバーを立てる必要がある_
1. [この記事](https://zenn.dev/sotszk/articles/b4e6a4e19d2e35) に従って`localhost.crt`, `localhost.key`ファイルを生成し、`/cert`以下に配置する
2. `yarn dev`の代わりに、`yarn dev:https`で起動する


# タスク管理
- Github projects

# デザイン
- Figma