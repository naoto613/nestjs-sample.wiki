## frontend, backend, batchのlabelを自動付与
https://dev.classmethod.jp/articles/github-actions-pull-request-labeler/<br>
actions/labeler@v2のバージョンは要調査<br>
labelをあらかじめ決める

## release-drafterでリリースノートを作成
参考：https://github.com/gofiber/fiber/blob/master/.github/release-drafter.yml<br>


## コミットログからラベルを貼る
https://zenn.dev/lulzneko/articles/labeling-pr-from-commitlog-with-githubactions


## releaseをした瞬間にファイルのバージョン更新
https://dev.classmethod.jp/articles/update-version-on-publish-release/<br>
同時にstagingとproductionのマージコミットを作る<br>
stagingとproductionのマージ時に、frontend、backendは中のファイルが更新されていたらawsにアップロード

