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

- 基本的な流れ
  - ボタンを押す。
  - ACTION (GET_SCORES_REQUEST) が発行される。テキストボックスに入った値が ACTION の１パラメータとして運ばれる。
  - saga が ACTION をキャッチし、API `call` する。ACTIONのパラメータに入ったテキストボックスの値が query parameter として使用される。
  - saga が API call の response (json) を取得し、引数にその response を指定して `put` で ACTION (GET_SCORES_SUCCESS) を発行する。
  - response の内容は、ACTION の構造体の要素として、ACTION (GET_SCORES_SUCCESS) を受け取る reducer に運ばれる。
  - ACTION (GET_SCORES_SUCCESS) を reducer が受け取り、ACTION から response を取り出して、state に詰める。
  - state が変化するので、ScoreList コンポーネントの render() が呼ばれる。
  - その render() の中で、props 経由で state に詰められた response を取り出し、UIに反映する。

## 今後の実行計画
- UI上のテキストボックスに入力したパラメータを使って API を呼ぶ。(済 : [#2](../../issues/2))
- css などを使って、見た目をマシにする。
