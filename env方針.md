https://mirumi.me/tech/231/

gpgを使って暗号化し、git secretsに暗号キーを置いておいて毎回解除して作成する（上のリンク参照）
1Passにも暗号キー置いておいて、ローカルでやるときはそれを使って解除。更新したいときはそれを使って変換。gitignoreにも入れておく。


https://qiita.com/ozaki25/items/3e2cf94f29bd0edc1979

dotenvでenvの設定をする

envは
* .env.development
* .env.test
* .env.staging
* .env.production<br>
を登録

本番環境で.env.productionとの差分読み込みを行いたいが、["node", "dist/src/main"]で開始するためにはdotenvは使えないため、.env.productionはすべての情報を記述し、本番環境デプロイ時に.envとしてファイルを作成する