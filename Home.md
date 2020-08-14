## ハマった内容

- `import aaa from './aaa'` という記述の `./` は必須。
- container component (containers/ScoreListContainer.js) の import を忘れないこと。
  - presentation component だけ import していたため、mapStateToProps が効いていなかった。

- reducer で state 直下の entries を return しているのに、component で参照する際に state.scores.entries の .scores. が必要であることが謎。
  - reducer では `return { entries : action.payload }` としているので、 state.entries になりそうだが。
    - そもそもこの .scores. はどこから来ているのか？ reducer を入れ子にして、scores という名前の reducer になっているからか？
      - [こちら](https://qiita.com/kazmaw/items/a2def8978127ffb11f92#5-1-container-component)の例の `post` も同じ事情に見える。
    - `return { entries : action.payload }` の形式でなく、state の構造体を変更するコーディングなら、.scores. は不要になるのかも。

## 備忘メモ

- 外部APIを呼ぶ際は、基本的には CORS の設定なしでは cross origin rule に引っかかって呼べない。
  - fetch()を使う場合は `mode: "cors"` をつけること。
  - 相手サーバ側で Access-Control-Allow-Origin ヘッダをレスポンスに入れることが必要。
