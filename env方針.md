https://mirumi.me/tech/231/

gpgを使って暗号化し、git secretsに暗号キーを置いておいて毎回解除して作成する（上のリンク参照）
1Passにも暗号キー置いておいて、ローカルでやるときはそれを使って解除。更新したいときはそれを使って変換。gitignoreにも入れておく。


https://zenn.dev/uttk/articles/6f2ef8571dbebe
これでenvの設定をする

envは
* .env.development
* .env.test
* .env.staging
* .env.production<br>
を登録