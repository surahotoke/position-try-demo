# position-try-demo
`position-try`とその周辺のものを触ってみました

## 使用したもの
- `position-area`
- `position-try`（`position-try-fallbacks`）
- `position-try-order`
- `position-visibility`
- `@position-try`

## 軽い説明（詳しい説明はコード内に）
- `position-area`が初期値であり、それがダメな場合に`position-try`のものになります
- `position-try-order`により、どのような優先順で選ぶかを決めれます
- `position-try`は5つまでしか有効にならず、6つ目以降は無視されます
- `position-visibility: no-overflow;`は、`position-try`が全て失敗して、どれも選択されなかった場合に非表示にします
- `@position-try`でオリジナルの`position-try`設定を作成できます（`position-try`プロパティ専用）  
  以下のプロパティのみが使用可能です
  - `position-anchor`
  - `position-area`
  - `inset`系
  - `margin`系
  - `width`, `min-width`, `max-width`
  - `height`, `min-height`, `max-height`
  - （`inline-size`, `block-size`も同様に）
  - `place-self`系

## デモページ
https://surahotoke.github.io/position-try-demo