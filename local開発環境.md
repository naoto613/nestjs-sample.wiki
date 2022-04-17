最初はCMDはコメントアウトした状態でdocker-compose up

docker-compose exec app shで中に入り、node_modulesのinstall<br>
yarn install

yarn install後はdocker-composeのcommandのコメントアウトを消し、毎回起動するようにする。
packageのinstall時はlocalでyarn addしてからdockerの中に入ってdocker-compose exec app yarn install


