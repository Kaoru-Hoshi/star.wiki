Secret
 データベース接続情報など機密情報をコンテナに渡す場合
　・Dockerビルド時に埋め込む
　　Dockerイメージを保存するレジストリに機密情報ごとアップロード
　　機密情報を変更した場合に再度イメージをビルドする必要がある
　・PodやDeploymentのマニュフェストに記載する
　　マニュフェストの管理が困難
　　複数のアプリケーションから利用したい場合に複数個所に記載する必要がある

上記の内容を改善する方法としてSecretがある

　Secretを定義しているマニュフェストはBase64でエンコードされているが
　暗号化されていないため、暗号化するにはkubesec（オープンソース）を利用する
　1つのSecretの中に複数のKey-Valueの値が保存される
　格納可能なデータサイズは1MB

* Secret
** Secretの分類
　Generic          スキーマは決まっていない。DB接続情報など
　TLS              TLS通信で利用するtls.crt(証明書),tls.key(秘密鍵）Ingressなどから利用する。
　Dickerレジストリ Dockerレジストリの認証情報。コンテナレジストリがプライベートリポジトリの場合には、Dockerイメージ取得の際に認証が必要
　Service Account　ServiceAccountの認証情報。Secret はトークンと証明書から構成されている。

** Secretをコンテナから利用する場合
　環境変数として渡す
　　・Secretの特定のKeyのみ
　　・Secret全てのKey
** Volumeとしてマウントする。
　　・Secretの特定のKeyのみ
　　・Secret全てのKey


