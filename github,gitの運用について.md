# 運用の流れ
`github`と`git`の運用方法にルールを設ける事になりました。
1. 作業単位で`issue`を発行
1. 担当者を`assign`する
1. `develop`からブランチ`feature/issues/xxx`（xxx=issue番号）を作成
1. 修整、動作確認後作業ブランチに`develop`をマージ
1. `develop`で動作確認後`push`して`プルリク`作成
1. `プルリク`がマージされ次第`issue`をクローズ