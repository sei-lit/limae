# 表現手法

design-mode で表現を置くときに引く索引。1 手法 1 ファイル。「使うとき」が今の目的と状態に合うものを選び、そのファイルを全文読む。合うものが無ければ、引かずに進む。

手法を足すときは `/limae:add-technique` を使う。ファイルの項目は、使うとき / 手法 / 出どころ の 3 つ。特定のプロダクト・施策・画面の話は書かず、どの画面にも当てはまる言い方で書く。

- [pitch-surface-custom-look](pitch-surface-custom-look.md) — 訴求の UI（帯、ポップアップ）に目を留めてほしいのに、既存の部品だけで組むと目立たないとき。
- [one-filled-primary-action](one-filled-primary-action.md) — 次にする操作を迷わず選んでほしいのに、操作の部品が同じ強さで並んでいて、主な操作が見分けにくいとき。
- [arrange-in-the-order-of-use](arrange-in-the-order-of-use.md) — 内容を確かめてから操作してほしいのに、情報と操作が読む順や手順の向きと逆に並んでいるとき。
- [choices-name-the-outcome](choices-name-the-outcome.md) — 選ぶ前に何が起きるかを分かってほしいのに、問いが長い説明の文で、答えが「はい / いいえ」になっているとき。
- [one-action-per-step](one-action-per-step.md) — 手順の途中で迷わず進んでほしいのに、先の手順の操作まで 1 つの画面にまとめて書いているとき。
- [drop-redundant-instructions](drop-redundant-instructions.md) — 説明を読まずに操作してほしいのに、ボタンや見出しで分かることを説明の文でもう一度書いているとき。
- [motion-explains-the-change](motion-explains-the-change.md) — 操作で画面がどう変わったかを分かってほしくて、UI に動き（出る・消える・開く・閉じる・押す・投げる）を付けるとき。長さ・緩急・バネ・慣性の値もここにある。
