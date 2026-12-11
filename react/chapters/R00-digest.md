# React 編

- **このページで学ぶこと**
  - DOM 版の家計簿が、React 版ではどういう形になっているか
  - JSX・state・フォーム・データの流れ・エフェクトの要点
  - JSX を書く・state を書き換えない・フォームに欄を足す・依存配列を直す、の 4 つの改修

---

## 進め方と決まり

React 編は、この 1 ページです。要点を 1 つ読むたびに、問題 1 問と改修 1 つで手を動かします。実践編を終えてから読みます。読むのは、実践編の家計簿を React で書き直したアプリです。

| フォルダ | 使い方 |
| --- | --- |
| `react/app/` | 読む用の完成版（React 版）。書き換えません |
| `react/exercises/R05-flow/` など | 改修用（完成版のコピー）。名前の先頭が、コマンドで使う章ID（`R05` など）です |
| `practice/app/` | 実践編で読んだ完成版（DOM 版）。見比べるために開きます |

| 改修 | 改修用フォルダ | 章ID |
| --- | --- | --- |
| 改修 1 | `react/exercises/R05-flow/` | `R05` |
| 改修 2 | `react/exercises/R03-state/` | `R03` |
| 改修 3 | `react/exercises/R04-form/` | `R04` |
| 改修 4 | `react/exercises/R06-effects/` | `R06` |

章ID の数字は、詳細版の章の番号です。改修の番号とは合いません。

- コマンドは、実践編の 4 つ（`npm run dev`・`npm test`・`npm run typecheck`・`npm run check`）と `npm run lint` を使います。`npm run lint` は**リンター**（型チェックでは見つからない、間違いになりやすい書き方を知らせる道具）を動かします。このページで使うのは改修 4 だけです。
- 改修の間は、画面を起動したターミナルをそのままにします。ほかのコマンドは、メニュー「ターミナル」→「新しいターミナル」で開いたターミナルで打ちます。改修ごとに起動する画面が違うので、次の改修に進む前に `Ctrl` + `C` で止めます。
- 動きを見るために試しに書き換えたファイルは、見終えたら元に戻します。戻すコマンド（`git restore ファイルのパス`）は、その問題に書いてあります。改修の途中のファイルは、試した行だけを手で戻します（`git restore` は、改修の分も含めて、まだ `git add` していない変更を全部消します）。
- 改修を 1 つ終えるごとに、コミットします（`git add 改修用フォルダ` と `git commit -m "React 編 改修: 題"`。題には、`入金元ごとの収入を足す` のように、改修の内容を書きます）。
- 問題は、15 分ほど考えて分からなければ、答えを開いて読みます。

## React とは、なぜ使うのか

**React は、画面を作るための JavaScript のライブラリ（よく使う機能をまとめた部品集）です。** 「この状態なら、画面はこの形」という関数（**コンポーネント**）を書くと、実際の画面をその形に合わせる仕事を、React が引き受けます。

実践編の DOM 版では、画面を変える仕事を、すべて自分で書いていました。画面が大きくなるほど、書く場所と、直し忘れる場所が増えます。React を使うと、次の所が変わります。

| | DOM 版（自分で書く） | React 版 |
| --- | --- | --- |
| 画面の形を書く場所 | `index.html` の骨組みと、`render.ts` の書き換えに分かれる | コンポーネントの中の 1 か所 |
| 画面の直し方 | どの要素をどう書き換えるかを 1 つずつ書き、状態を変えるたびに `render` を自分で呼ぶ | 状態から画面の形を返す関数を書くだけ。画面をその形に合わせるのは React |
| 画面の分け方 | 関数に分ける | 部品（コンポーネント）に分け、タグのように組み合わせる |

その代わりに、React の書き方の決まり（状態は書き換えずに新しく作る、など）を守って書きます。

## 地図：React の動きと、コンポーネント

最初に React 版の完成版を起動し、明細の追加・絞り込み・削除を試します。動きは DOM 版と同じです（保存した明細がなければ、最初は 0 件です。実践編で保存した明細があれば、それが出ます）。見たら、`npm run dev` を実行したターミナルで `Ctrl` + `C` を押して、画面を止めます。

```sh
npm run dev rapp
```

最初の画面は、React が作ります。`main.tsx` が、保存した明細を読み込み、いちばん上のコンポーネント `App` と一緒に React に渡します。React が `App` を呼び、返ってきた形に合わせて画面を作ります。

その後は、明細の追加のような操作のたびに、図0-1 の ①〜⑤ の順に進みます。

1. 画面で操作すると、その操作のために用意した関数が動きます（ボタンやフォームに、あらかじめ渡しておきます。要点 3）。
2. その関数が、状態の更新を React に頼みます（`setState` という関数を呼びます。要点 2）。
3. React が、新しい状態を覚えます。
4. React が、コンポーネントの関数をもう一度呼びます。関数は、新しい状態から **JSX**（HTML のタグに似た書き方）を返します。
5. React が、前の JSX と違う所だけを、画面に反映します。

① の関数は自分で書き、その中から、React が用意した `setState` を呼びます（②）。③〜⑤ は React がします。④ で呼ばれるコンポーネントの関数も自分で書きますが、いつ呼ぶかは React が決めます。明細を追加する例では、① で動くのは `EntryForm` の `handleSubmit` と、そこから呼ばれる `App` の `handleAdd`、④ で呼ばれるのは `App` です（要点 2）。

![操作のたびに繰り返す流れ。画面で操作すると、渡しておいた関数が動き、setState を呼んで、状態の更新を React に頼む。ここまでは自分で書く。その先は React がする。React は新しい状態を覚え、コンポーネントの関数をもう一度呼ぶ。関数は、新しい状態から JSX を返す。React は、前の JSX と違う所だけを画面に反映する。DOM 版では、update と render を自分で書いていた。](images/R01-react-loop.svg "図0-1 React 版で、操作のたびに繰り返す流れ")

コンポーネントは 6 つあります。ファイルは、`react/app/src/App.tsx` と、`react/app/src/components/` の 5 つです。JSX の中に別のコンポーネントを置く側が**親**、置かれる側が**子**です。図0-2 は、親子のつながりと役割です。

![いちばん上に App があり、state を持つ。App の下に、4 つの子が横に並ぶ。EntryForm は明細を追加するフォーム、FilterBar は月と種別の絞り込み、Summary は集計、EntryList は明細の一覧。EntryList の下に、その子の EntryItem がある。EntryItem は一覧の 1 行で、明細の数だけ置く。](images/R00-tree.svg "図0-2 コンポーネントの親子のつながり")

![家計簿の画面に、コンポーネントの枠を重ねた図。画面全体が App。「明細を追加する」の区画のフォームが EntryForm。「集計」の区画の月と種別の選択欄が FilterBar、その下の収入・支出・収支と分類ごとの支出が Summary。「明細」の区画の一覧が EntryList で、その 1 行が EntryItem。](images/R00-components.svg "図0-3 画面の各部分と、コンポーネント")

**明細と絞り込みの state（状態）は、いちばん上の `App` が持ちます。子には、props（タグの属性の形で渡す値）で渡します。**

`state.ts`・`summary.ts`・`validate.ts` など、画面に触らないファイルは、DOM 版と同じ内容のまま使います。

---

## 要点 1：JSX とコンポーネント

### JSX：タグを値として書く

**JSX は、画面に出したい形を、HTML のタグに似た書き方で書く構文です。** 書いた JSX は値になるので、関数の戻り値にできます。JSX を書く TypeScript のファイルには、`.tsx` という拡張子を付けます（JSX を書かないファイルは `.ts` のまま）。

JSX は「画面をこの形にしてください」という、React への注文です。タグを書いても、その場で画面の要素ができるわけではありません。React が、注文に合わせて画面の要素を作ります。

`react/app/src/components/Summary.tsx`（9〜32行目）

```tsx
export function Summary({ entries }: SummaryProps) {
  const balance = balanceOf(entries);

  return (
    <>
      <dl className="totals">
        <dt>収入</dt>
        <dd>{formatYen(totalOf(entries, "income"))}</dd>
        <dt>支出</dt>
        <dd>{formatYen(totalOf(entries, "expense"))}</dd>
        <dt>収支</dt>
        <dd className={balance < 0 ? "negative" : "positive"}>{formatYen(balance)}</dd>
      </dl>
      <h3>分類ごとの支出</h3>
      <ul className="plain-list">
        {totalsByCategory(entries).map(({ category, total }) => (
          <li key={category}>
            {category}: {formatYen(total)}
          </li>
        ))}
      </ul>
    </>
  );
}
```

![左に Summary.tsx の JSX、右に画面の集計の区画。{formatYen(totalOf(entries, "income"))} の所に「200,000円」が入る。className={balance < 0 ? "negative" : "positive"} で、収支の「198,000円」の色が決まる。totalsByCategory(entries).map(…) の <li> が、「交通費: 1,200円」「食費: 800円」の 2 行になる。](images/R00-jsx-screen.svg "図0-4 JSX と、画面に表示されるもの")

| 書き方 | 意味 | `Summary.tsx` の行 |
| --- | --- | --- |
| `{式}` | 式の値が、その場所に入る。囲まないと、文字としてそのまま表示される | 16 行目の `{formatYen(…)}` |
| `className="…"`・`className={式}` | 属性。決まった文字列は `" "`、式は `{ }` で書く。`class` は `className` と書く | 14 行目の `<dl className="totals">`、20 行目の収支の `<dd className={…}>` |
| `配列.map((…) => <li key={…}>…</li>)` | `map` で、配列の値を 1 つずつ JSX にする。`=>` の後ろの `<li>` が、1 件分の戻り値（`key` は、表の下で読みます） | 24〜28 行目の `totalsByCategory(entries).map(…)` |
| `<>` と `</>` | 隣り合うタグを、1 つの JSX にまとめる（隣り合うタグは、そのままでは 1 つの値にならない）。画面に要素は増えない | 13 行目（`return (` の次）と、30 行目（`);` の前） |

- `{ }` に JSX の配列を入れると、React が順に並べて表示します。
- `{ }` は、テンプレートリテラルの `${ }` と同じく、式を書く場所です。タグの中身にも、属性の値にも書けます。`${ }` と違い、値を文字列に変えないので、関数や配列もそのまま渡せます。
- タグは必ず閉じます。中身のないタグは、`<input />` のように `/>` で閉じます。

**`key` は、React が行を見分けるための印です。** 明細が追加・削除されたとき、React は `key` を手がかりに、前の一覧と新しい一覧のどの行が同じ行かを調べます。付け忘れると、Console に警告が出ます。`key` には、一覧の中でほかの行と重ならず、変わらない値を渡します（上の例では `category`、明細の一覧では `entry.id`）。

条件で表示を変えるには、`{ }` の中に `条件 && A` か `条件 ? A : B` を書きます。`条件 && A` は、条件が `true` のときだけ A を表示します。`条件 ? A : B` は、A と B を出し分けます。

`左 && 右` の値は、左が `false` として扱われる値（`false`・`0`・`""` など）なら、左そのものです。そうでなければ、右です。たとえば、`false && <p>A</p>` の値は `false`、`true && <p>A</p>` の値は `<p>A</p>` です。

| `{ }` の中の式の値 | 画面 |
| --- | --- |
| タグ（JSX） | そのタグの要素が表示される |
| 文字列、数 | その文字・数字が表示される |
| `true`・`false`・`null`・`undefined` | 何も表示されない |

> **DOM 版では**
> 表示しない要素も HTML に置いておき、`hidden` のクラスを付け外しして隠していました（`classList.toggle("hidden", …)`）。React 版では、表示しない要素は、画面に作りません。

### コンポーネントと props

**コンポーネントは、JSX を返す関数です。** 名前は大文字で始めます（パスカルケース）。使う側は、関数を自分では呼ばず、JSX の中にタグとして書きます。**大文字で始まるタグを書くと、React がその名前の関数を呼び、返ってきた JSX をその場所に入れます。**

タグに書いた属性は、1 つのオブジェクトにまとめて、関数の引数に渡されます。これを **props** と呼びます。`App.tsx` は、6 行目で `Summary` を `import` し、100 行目で `<Summary entries={visibleEntries} />` と使っています。

![左は親の App.tsx の 100 行目で、JSX の中に Summary のタグを書いている。属性の entries は子が受け取る名前、波かっこの中の visibleEntries は親の変数。右は子の Summary.tsx の 9 行目で、関数 Summary が引数の props から entries を取り出し、JSX を返す。左から右への矢印は、React が Summary を呼び、visibleEntries の配列を entries という名前で渡すこと。右から左への矢印は、Summary が返した JSX が、タグを書いた場所に入ること。](images/R00-use-component.svg "図0-5 タグを書くと、React が関数を呼ぶ")

- `{ entries }` は、引数の分割代入です（本編第4章）。引数を `props` で受け取って `props.entries` と読む代わりに、引数の所で `entries` を取り出しています。props の型は、`Summary.tsx` の 5〜7 行目の `type SummaryProps = { entries: Entry[]; };` です。
- 小文字で始まるタグ（`<dl>`・`<li>`）は、HTML の要素です。大文字で始まるタグは、コンポーネントです。
- props の名前は、コンポーネントを書く人が決めます。`entries` は `Summary` の作者が決めた名前で、HTML の決まった属性ではありません。値には、文字列や配列のほかに、関数も渡せます（要点 3）。

> **DOM 版では**
> 画面の部分ごとに `renderSummary(visibleEntries, elements)` のような関数を作り、`render` から自分で呼んでいました。

## 問題 1：支出があるときだけ見出しを出す

集計の「分類ごとの支出」の見出しは、支出が 1 件もないときにも表示されます。そこで、支出があるときだけ見出しを出そうとして、`Summary.tsx` の 22 行目を、次のように書き換えたとします。

```tsx
      {totalsByCategory(entries).length && <h3>分類ごとの支出</h3>}
```

1. 支出が 1 件以上あるとき、この行は何を表示しますか。
2. 支出が 1 件もないとき、この行は何を表示しますか。
3. ねらいどおりに動くようにするには、どう直しますか。

<details>
<summary>答えと解説</summary>

1. **見出し「分類ごとの支出」**。配列の長さは 1 以上なので、式の値は `<h3>` です。
2. **`0`**。配列の長さは `0` で、`false` として扱われるので、式の値は `0` そのものです。React は数の `0` をそのまま表示します。
3. **左側を、`true` か `false` になる式にします**。`{totalsByCategory(entries).length > 0 && <h3>分類ごとの支出</h3>}` と書けば、支出がないときの式の値は `false` で、何も表示されません。

![集計の区画。種別を「収入」にして、支出が 1 件もない状態。収入・支出・収支のすぐ下の、「分類ごとの支出」の見出しがあった所に、数の 0 が表示されている。](images/R00-zero.svg "図0-6 見出しの位置に 0 が表示される")

</details>

## 改修 1：集計に「入金元ごとの収入」を足す

集計の「分類ごとの支出」の下に、「入金元ごとの収入」の一覧を足します。改修用フォルダは `react/exercises/R05-flow/`（章ID は `R05`）です。

![集計の区画を、直す前と直した後で並べた図。直す前は、収入・支出・収支と、「分類ごとの支出」の交通費と食費の 2 行。直した後は、その下に「入金元ごとの収入」の見出しと、「給料: 200,000円」「副業: 30,000円」の 2 行が増える。](images/R00-sources.svg "図0-7 集計に足す「入金元ごとの収入」")

入金元ごとに合計する関数 `totalsBySource` は、改修用フォルダの `src/summary.ts` に用意してあります。足りないのは、画面に表示する部分です。

**進め方**

#### 一覧を表示する

1. この改修の画面を起動する
   ```sh
   npm run dev R05
   ```
   - 画面が表示されたら、入金元と月が違う収入を 2 件追加します（たとえば、10 月の「給料」と 11 月の「副業」。図0-7 は、支出も入れた画面です）
   - **こうなれば OK**：一覧にその 2 件があり、「集計」の月の欄で、両方の月を選べる
2. `react/exercises/R05-flow/src/components/Summary.tsx` の、「分類ごとの支出」の一覧（`</ul>`）の下に、見出しと一覧を足す
   - 見出しは `<h3>入金元ごとの収入</h3>` です
   - 一覧の形は、すぐ上の「分類ごとの支出」と同じです。`totalsBySource(entries)` は、`{ source, total }` の配列を返します
   - `key` には、`source` を渡します
   - 先頭の `import { balanceOf, totalOf, totalsByCategory } from "../summary.ts";` の `{ }` の中に、`totalsBySource` を足します
   - **こうなれば OK**：集計に「入金元ごとの収入」の見出しと、「給料: 200,000円」の形の行が表示される

#### 収入がないときは、見出しも出さない

3. 収入が 1 件もないときは、見出しと一覧の両方を表示しないようにする
   - `totalsBySource(entries)` の結果は、条件と一覧の両方で使うので、`return` の前で変数（たとえば `sourceTotals`）に入れます
   - 条件は、`配列.length > 0` のように、`true` か `false` になる式にします（問題 1）
   - 見出しと一覧の 2 つは、`<>` と `</>` で囲んで 1 つにまとめてから、`{条件 && (…)}` の `( )` に入れます
   ```sh
   npm test R05
   ```
   - **こうなれば OK**：「テスト: OK」
4. 画面で次を 1 つずつ試す
   - [ ] 収入があるとき、「入金元ごとの収入」に、入金元ごとの合計が、金額の大きい順に表示される
   - [ ] 同じ入金元の収入を 2 件追加すると、1 行にまとまり、金額が合計になる
   - [ ] 「集計」の種別を「支出」に変えると、見出しと一覧が消える。`0` のような余分な文字も出ない
   - [ ] 種別を「すべて」に戻し、手順 1 で使った月の 1 つで絞り込むと、その月の収入だけが入金元ごとに合計される。ほかの月にしかない入金元は消える
   - [ ] Console に、`key` の警告（`Each child in a list should have a unique "key" prop.`）が出ていない

#### 仕上げる

5. 画面を `Ctrl` + `C` で止め、型チェックとテストを実行する
   ```sh
   npm run check R05
   ```
   - **こうなれば OK**：「型チェック: OK」「テスト: OK」
6. 自分の変更を差分で読む
   ```sh
   git diff react/exercises/R05-flow
   ```
   - **こうなれば OK**：`Summary.tsx` の 1 つのファイルだけが表示される
   - 読んだら、コミットします
   ```sh
   git add react/exercises/R05-flow
   git commit -m "React 編 改修: 入金元ごとの収入を足す"
   ```

**テストで確かめるもの**

| 表示するもの | 画面の HTML |
| --- | --- |
| 給料 200,000 円の収入がある `Summary` | 「分類ごとの支出」の一覧の後に、`<h3>入金元ごとの収入</h3>`、`<ul class="plain-list">`、`<li>給料: 200,000円</li>`、`</ul>` |
| 副業 30,000 円と給料 180,000 円の `Summary` | `<li>給料: 180,000円</li>`、`<li>副業: 30,000円</li>` の順 |
| 支出だけの `Summary` | 「分類ごとの支出」の一覧の `</ul>` で終わる |

<details>
<summary>ヒント 1：どこを見ればよいか</summary>

- 一覧の形：`Summary.tsx` の 22〜29 行目
- 計算の結果を変数に入れている例：`Summary.tsx` の 10 行目
- `条件 && <タグ>` の例：`EntryList.tsx` の 18 行目

</details>

<details>
<summary>ヒント 2：書き出し</summary>

- `import` に `totalsBySource` を足し、`const balance = …;` の下に `const sourceTotals = totalsBySource(entries);` を足します。
- 「分類ごとの支出」の `</ul>` の下に、次を足します。

  ```tsx
        {sourceTotals.length > 0 && (
          <>
            <h3>入金元ごとの収入</h3>
            <ul className="plain-list">
              {sourceTotals.map(({ source, total }) => (
                <li key={source}>
                  {source}: {formatYen(total)}
                </li>
              ))}
            </ul>
          </>
        )}
  ```

</details>

<details>
<summary>テストや画面がうまくいかないとき</summary>

テストの表示で、`-` で始まる行は「テストが期待しているのに、画面にない行」、`+` で始まる行は「画面にあるのに、テストが期待していない行」です。

| 表示 | よくある原因 |
| --- | --- |
| テスト「収入が 1 件もないとき、入金元ごとの収入の見出しを表示しない」で `+ '</ul>0'` と `- '</ul>'` | `sourceTotals.length && (…)` と書いています。長さが `0` のとき、`0` が表示されます。`sourceTotals.length > 0 &&` にします |
| 同じテストで、`+ '<h3>入金元ごとの収入</h3>'` が出る | 条件を付けずに、見出しと一覧を足しています（手順 3 がまだです） |
| 同じテストで、`+ '<ul class="plain-list">'` と `+ '</ul>'` だけが出る | 見出しにだけ条件を付けています。一覧も、`<>` の中に入れます |
| テストで、ファイルの名前の行（`Summary.test.ts` など）が `✖` になる。型チェックで `JSX expressions must have one parent element.` | `条件 && (…)` の `( )` の中に、`<h3>` と `<ul>` を並べています。`<>` と `</>` で囲みます |
| 画面が真っ白になり、Console に `totalsBySource is not defined` と出る。テストで `ReferenceError [Error]: totalsBySource is not defined` が出て、`App` のテストも `✖` になる。型チェックで `Cannot find name 'totalsBySource'.` | `Summary.tsx` で `totalsBySource` を `import` していません |
| Console に `Each child in a list should have a unique "key" prop.` | `<li>` に `key` を付けていません |

表示の読み方は、[つまずき集](../../troubleshooting.md) にあります。

</details>

解答例：[react/solutions/R05-flow/src/components/Summary.tsx](../solutions/R05-flow/src/components/Summary.tsx)

---

## 要点 2：state

### state：更新すると、関数がもう一度呼ばれる

**state（状態）は、コンポーネントが覚えておく値です。** `useState` で作り、`setState` で更新します。更新すると、React がコンポーネントの関数をもう一度呼びます。React がコンポーネントの関数を呼んで JSX を受け取ることを**レンダー**、state の更新でもう一度呼ぶことを**再レンダー**と呼びます。

`react/app/src/App.tsx`（24〜25行目）

```tsx
export function App({ initialEntries }: AppProps) {
  const [state, setState] = useState(createInitialState(initialEntries));
```

`react/app/src/App.tsx`（59〜61行目）

```tsx
  function handleAdd(entry: Entry): void {
    setState((prev) => addEntry(prev, entry));
  }
```

- `useState(最初の値)` は、呼ばれるたびに、「今の値」と「更新する関数」の 2 つが入った配列を返します。25 行目は、それを分割代入（本編第4章）で `state` と `setState` に取り出しています。2 つの名前は、自分で決めます。
- state は、React が関数の外で覚えています。関数の中の普通の変数は呼ばれるたびに作り直されますが、state は消えません。`useState` の引数（最初の値）が使われるのは、最初に呼ばれたときだけです。
- `setState` に渡すのは、新しい state そのものか、新しい state を作る関数です。60 行目は関数を渡す形で、React が `prev` にいちばん新しい state を入れて呼びます。

明細を追加したときの動きを、図0-1 に当てはめます。`handleAdd` が `setState` を呼ぶのが ②、React が `addEntry` の戻り値を新しい state として覚えるのが ③、`App` を再レンダーするのが ④ です。

- `handleAdd` は、`EntryForm` に `onAdd` という名前の props で渡してあり、「追加」を押して入力の検査に通ると呼ばれます（要点 3）。
- ④ では、`App` が新しい state から JSX を返します。`App` の JSX に置いた 4 つの子と、`EntryList` の中の `EntryItem` も呼ばれます。

> **DOM 版では**
> `update` の中で、`state = next;` と状態を入れ替え、`render(state, elements);` を自分で呼んでいました。React 版では、`setState` を呼ぶだけです。新しい state を覚えるのも、関数を呼び直す（再レンダー）のも、React がします。

> **フック**
> `useState` のように、`use` で始まる React の関数を、**フック**と呼びます。フックは、コンポーネントの関数の一番上の階層（`if`・`for` や、中に書いた関数の外側）で、毎回同じ順番で呼びます。React は、画面に置いたコンポーネントごとに state を覚え、その中で「何番目の `useState` か」で見分けています。

### state は、その回の値のまま

**`setState` のすぐ後で `state` を読んでも、前の値のままです。** `setState` は、「次はこの値で呼んでください」と React に頼むだけで、今の `state` は変えません。

`App` が呼ばれる 1 回 1 回を、ここでは「回」と呼びます。図0-8 の左右の枠が、1 回ずつです。図は、`setState` のすぐ後で件数を表示した場合です（図の `console.log` は、説明のために足した行です）。

![左右に 2 つの枠がある。左は前の回に呼ばれた App で、state.entries は明細 2 件。その回に作った handleAdd は、この state を覚えている。handleAdd の中で setState を呼ぶと、「次はこの値で」と React に頼み、矢印が右の枠の state に向かう。その後の console.log(state.entries.length) は、覚えている左の state を読むので 2 を出す。右は次の回に呼ばれた App で、state.entries は明細 3 件。handleAdd も新しく作られ、右の state を覚えている。下の EntryForm の onAdd は、右の新しい handleAdd を指している。次に「追加」を押すと、右の handleAdd が動く。](images/R03-snapshot.svg "図0-8 state は、その回の値のまま")

- 明細を覚えているのは React です。変数の `state` は、その回に `App` が React から受け取った値です。
- `handleAdd` も回ごとに作られ、作られた回の `state` を読みます。関数は、作られた場所の変数を覚えています（本編第3章）。

前の state から次の state を作るときは、`state` を読まずに、60 行目のように関数を渡します。`state` を読んで作ると、1 つの操作の中で `setState` を続けて 2 つ呼んだときに、先に呼んだ分が消えます。

```tsx
setState(addEntry(state, a)); // state は、a を足す前の値
setState(addEntry(state, b)); // 同じ state に b を足すので、a は残らない
```

関数を渡す形なら、a も b も残ります。React は、2 つ目の関数の `prev` に、a を足した後の state を入れて渡します。

```tsx
setState((prev) => addEntry(prev, a));
setState((prev) => addEntry(prev, b)); // prev には、a がもう入っている
```

### state は書き換えず、新しく作る

**配列やオブジェクトの state を更新するときは、元を変えずに、新しい配列やオブジェクトを作って渡します。**

`react/app/src/state.ts`（14〜16行目）

```ts
export function addEntry(state: AppState, entry: Entry): AppState {
  return { ...state, entries: [...state.entries, entry], formErrors: [] };
}
```

- 外側の `{ ...state, … }` は、前の state のプロパティを並べてから、`entries` と `formErrors` を上書きします。
- 内側の `[...state.entries, entry]` は、前の明細を並べて、最後に 1 件足した新しい配列です（スプレッド構文。本編第4章）。

React は、前の state と、`setState` で渡された新しい state を `===` で比べて、変わったかを判断します。正確には `Object.is` という比べ方で、配列やオブジェクトでは `===` と同じ結果です。配列やオブジェクトの `===` は、中身ではなく、同じものかどうかを比べます（本編第4章）。

React が比べるのは、state 全体（外側のオブジェクト）です。下の表は、その中の明細の配列だけを取り出して比べたものです。

| | 書き方 | 明細を足す例 | 操作の後の明細の配列を、元の `state.entries` と `===` で比べると |
| --- | --- | --- | --- |
| 元を書き換える（使わない） | `push`・`splice`、プロパティへの代入 | `state.entries.push(entry)` | 同じもの（中身を足しても、同じ配列のまま） |
| 新しく作る（使う） | `filter`・`map`・`[...配列, 値]`・`{ ...オブジェクト, 変える項目 }` | `[...state.entries, entry]` | 別のもの（新しく作った配列） |

**新しい state でも、上書きしなかったプロパティ（`filter` など）は、前と同じ配列やオブジェクトをそのまま使います。** `addEntry` が返す state は、`entries` が新しい配列で、`filter` は前と同じオブジェクトです。図0-9 は、明細 a・b がある状態に、`addEntry` で c を足したときです。

![左は前の state、右は addEntry が返した新しい state で、2 つは別のオブジェクト。前の state の entries は、明細 a・b の配列を指す。新しい state の entries は、明細 a・b・c の新しい配列を指す。=== で比べると、前の配列と違う。filter は、前の state も新しい state も、同じ 1 つのオブジェクトを指す。=== で比べると、同じ。](images/R00-new-state.svg "図0-9 新しい state と、前と同じまま使われるもの")

props で受け取った配列やオブジェクトも、書き換えません。子に届くのは、コピーではなく、親が渡した配列そのものです（本編第4章）。子の中で `push` すると、親の配列を書き換えることになります。

## 問題 2：書き換えた state を渡す

改修用フォルダ `react/exercises/R03-state/` の `src/App.tsx` の `handleAdd` を、試しに次のように書き換えたとします（改修 2 で直す不具合とは別の話です）。

```tsx
  function handleAdd(entry: Entry): void {
    state.entries.push(entry);
    setState(state);
  }
```

種別を変えたときの処理は、同じ `App.tsx` の `handleFilterChange` と、`src/state.ts` の `setFilter` で読めます。画面は、次の状態から始めます。

- 分類の選択肢が出ている（ページを開いてすぐは、分類の読み込みで画面が更新されます）
- 「集計」の月と種別は「すべて」

1. 日付と金額を入れて、支出を 1 件「追加」します。`push` の後、`state.entries` の中身は何件増えていますか。一覧の行は増えますか。
2. そのまま「集計」の種別を「支出」に変えると、一覧はどうなりますか。

予測を書いたら、`npm run dev R03` で起動して試せます。試した後は、`App.tsx` を `git restore react/exercises/R03-state/src/App.tsx` で戻します。

<details>
<summary>答えと解説</summary>

1. **配列の中身は 1 件増えていますが、一覧の行は増えません。** `setState` に渡した `state` は、前の state と同じオブジェクトです。React は変わっていないと判断し、`App` を再レンダーしません。一覧も集計も変わりません。
2. **追加したはずの明細が、一覧に現れます。** 種別を変えると、`state.ts` の `setFilter`（絞り込みを変える関数）が新しい state を作るので、`App` がもう一度呼ばれます。`push` で足した明細は配列に入っているので、このときに表示されます。

| 操作 | `setState` に渡す state | `state.entries` の中身 | 一覧 |
| --- | --- | --- | --- |
| 「追加」を押す | 前と同じオブジェクト | 1 件増えている | 変わらない |
| 種別を「支出」に変える | 新しいオブジェクト | そのまま | 増えた 1 件が出る |

- 「追加」を押すと、日付・金額・メモの欄は空に戻ります。入力欄の値は `EntryForm` が自分の state に持っていて、そちらは正しく更新されるからです。
- この明細は、ページを読み込み直すと消えます。保存は `state.entries` が前と違う配列になったときに動きますが、`push` では同じ配列のままです（仕組みは、要点 4 のエフェクトで読みます）。

</details>

## 改修 2：削除しても明細が消えない不具合を直す

改修用フォルダ `react/exercises/R03-state/`（章ID は `R03`）の家計簿は、「削除」を押しても明細が消えません。原因を読み、直します。

**進め方**

#### 症状を見る

1. この改修の画面を起動する
   - 問題 2 で起動したままなら、その画面を読み込み直して使います
   ```sh
   npm run dev R03
   ```
   - **こうなれば OK**：家計簿の画面が表示される
2. 「集計」の月と種別を「すべて」にして、月の違う明細を 2 件追加し、1 件の「削除」を押して、次を 1 つずつ見る
   - [ ] 「削除」を押しても、行が消えない
   - [ ] 「集計」の種別を「支出」に変え、「すべて」に戻すと、その行が消えている
   - [ ] ページを読み込み直すと、その行が戻っている（保存された明細は、削除の前のままです。保存の仕組みは、要点 4 で読みます）

#### 原因を読む

3. `react/exercises/R03-state/src/state.ts` の `removeEntry`（18〜29行目）を読み、要点の決まり（state は書き換えず、新しく作る）に合わない行を探す
   ```ts
   export function removeEntry(state: AppState, id: string): AppState {
     const index = state.entries.findIndex((entry) => entry.id === id);
     if (index !== -1) {
       state.entries.splice(index, 1);
     }
     const { month } = state.filter;
     const monthRemains = month === "all" || state.entries.some((entry) => monthOf(entry.date) === month);
     if (!monthRemains) {
       state.filter.month = "all";
     }
     return state;
   }
   ```
   - `配列.findIndex(関数)` は、関数が `true` を返す最初の要素の位置を返します。見つからなければ `-1` です
   - `配列.splice(位置, 1)` は、その位置の要素を 1 つ取り除きます。元の配列を書き換えます
   - `配列.some(関数)` は、関数が `true` を返す要素が 1 つでもあれば `true` を返します（本編第7章）
   - **こうなれば OK**：元の配列やオブジェクトを書き換えている行と、受け取った `state` をそのまま返している行を見つけた
4. テストを実行する
   ```sh
   npm test R03
   ```
   - 2 つのテストは、`removeEntry` に渡した**元の** state を調べています。`actual` は呼んだ後の元の値、`-` は期待した値にだけある行です
   - `A !== B` の表示は、左の `A` が実際の値、右の `B` が期待する値です
   - **こうなれば OK**：`removeEntry` の、名前の違う 2 つのテストが `✖` になり、最後に「テスト: 不合格あり」と出る（「失敗の内容」にも、同じ名前がもう一度出ます）

#### 直す

5. `removeEntry` の、明細を除く所を書き直す
   - 19〜22 行目（`findIndex` と `splice` の 4 行）を、次の 1 行に置き換えます。`filter` は、元の配列を変えずに、条件に合う要素だけの新しい配列を作ります（本編第7章）。残すのは、`id` が違う明細です
   ```ts
     const entries = state.entries.filter((entry) => /* 残す条件 */);
   ```
   - 最後の `return state;` を、`return { ...state, entries };` に替えます。`entries` だけを新しい配列にした、新しい状態を返します
   - 間の行（月を調べる所）は、手順 6 で直します
   ```sh
   npm test R03
   ```
   - **こうなれば OK**：`✖` が、テスト「絞り込み中の月の明細がなくなったら、月の絞り込みを外す」の 1 つだけになる（「失敗の内容」にも出ます）
6. 月の絞り込みを外す所を書き直す
   - `monthRemains` の行の `state.entries.some(…)` を、`entries.some(…)` に替えます。その月の明細が残っているかは、新しく作った配列で調べます（`state.entries` は、除く前のままです）
   - `if (!monthRemains) { … }` の 3 行を消します。`state.filter.month = "all";` は、元のオブジェクトを書き換えています
   - 代わりに、返す状態に `filter:` を足します。削除した後もその月の明細が残っていれば（`monthRemains` が `true`）、絞り込みはそのまま（`state.filter`）です。残っていなければ、月だけを `"all"` にした新しいオブジェクトにします
   - 一部だけを変えた新しいオブジェクトは、`{ ...元のオブジェクト, 変える項目 }` で作ります（本編第4章）
   ```ts
     return { ...state, entries, filter: monthRemains ? state.filter : /* 月だけを変えた新しいオブジェクト */ };
   ```
   ```sh
   npm test R03
   ```
   - **こうなれば OK**：「テスト: OK」
7. 画面で次を 1 つずつ試す
   - [ ] 「削除」を押すと、その行がすぐに消える
   - [ ] ページを読み込み直しても、削除した行は戻らない
   - [ ] 月で絞り込み、その月の最後の 1 件を削除すると、月の絞り込みが「すべて」に戻る

#### 仕上げる

8. 画面を `Ctrl` + `C` で止め、型チェックとテストを実行する
   ```sh
   npm run check R03
   ```
   - **こうなれば OK**：「型チェック: OK」「テスト: OK」
9. 自分の変更を差分で読む
   ```sh
   git diff react/exercises/R03-state
   ```
   - **こうなれば OK**：`state.ts` の 1 つのファイルだけが表示される（問題 2 で書き換えた `App.tsx` が出たら、`git restore react/exercises/R03-state/src/App.tsx` で戻す）
   - 読んだら、コミットします
   ```sh
   git add react/exercises/R03-state
   git commit -m "React 編 改修: 削除の不具合を直す"
   ```

**テストで確かめるもの**

`before` は、`id` が `a`・`b`・`c`・`d` の 4 件の明細を持つ状態です。

| 呼び出し | 返す値・確かめること |
| --- | --- |
| `removeEntry(before, "b")` | 明細の `id` が `a`・`c`・`d` の状態 |
| `removeEntry(before, "b")` の後の `before` | 明細は 4 件のまま |
| `removeEntry(before, "b")` | `before` とは別のオブジェクト。`entries` も別の配列 |
| 月と種別で絞り込んだ状態から、その月の最後の 1 件を除く | 月が `"all"`、種別はそのままの状態。元の状態の月は変わらない |

<details>
<summary>ヒント 1：どこを見ればよいか</summary>

- 書き換えている行：21 行目（`splice`）と 26 行目（`state.filter.month = "all";`）
- そのまま返している行：28 行目（`return state;`）
- 新しく作って返す形の例：同じファイルの `addEntry` と `setFilter`

</details>

<details>
<summary>ヒント 2：書き出し</summary>

- 明細を除く：`const entries = state.entries.filter((entry) => entry.id !== id);`
- 返す値：`return { ...state, entries, filter: monthRemains ? state.filter : { ...state.filter, month: "all" } };`

</details>

<details>
<summary>テストや画面がうまくいかないとき</summary>

| 表示 | よくある原因 |
| --- | --- |
| テスト「受け取った状態を変えず、新しい状態を返す」で、`actual` が `[ 'a', 'c', 'd' ]` | `state.entries = state.entries.filter(...)` のように、受け取った `state` のプロパティに代入しています。新しい配列は、別の変数に入れます |
| テスト「id が一致する明細だけを除く」で `+ 'b'` だけが出て、テスト「受け取った状態を変えず、新しい状態を返す」で `not to be reference-equal` | 最後の `return state;` が残っていて、受け取った `state` をそのまま返しています。`return { ...state, entries };` に替えます（手順 5） |
| テスト「id が一致する明細だけを除く」で `+ 'b'` と `- 'a'` `- 'c'` `- 'd'` | `filter` の条件が逆（`entry.id === id`）で、削除する明細だけが残っています。残すのは、`id` が違う明細です |
| テスト「絞り込み中の月の明細がなくなったら、月の絞り込みを外す」で `'all' !== '2026-10'` | `state.filter.month = "all";` が残っています。元の `filter` を書き換えずに、`{ ...state.filter, month: "all" }` で新しく作ります |
| テスト「絞り込み中の月の明細がなくなったら、月の絞り込みを外す」で `'2026-10' !== 'all'` | その月の明細が残っているかを、除く前の `state.entries` で調べています。新しく作った配列で調べます（手順 5 を終えた時点では、この表示で合っています。手順 6 で直します） |
| テスト「絞り込み中の月の明細がなくなったら、月の絞り込みを外す」で `+ undefined` と `- 'expense'`。型チェックで `Type 'Filter \| { month: string; }' is not assignable to type 'Filter'.` | `{ month: "all" }` とだけ書いて、種別が消えています。`{ ...state.filter, month: "all" }` と、元のプロパティを並べてから月を変えます |
| テスト「絞り込み中の月の明細がなくなったら、月の絞り込みを外す」で `'all' !== 'expense'` | 月の絞り込みを外すときに、種別まで `"all"` にしています。`{ ...state.filter, month: "all" }` の形で、月だけを変えます |

表示の読み方は、[つまずき集](../../troubleshooting.md) にあります。

</details>

解答例：[react/solutions/R03-state/src/state.ts](../solutions/R03-state/src/state.ts)

---

## 要点 3：フォームとデータの流れ

### フォーム：入力欄の値は、state が持つ

**入力欄に表示する値は、state が持ちます。** 文字の入力欄では、`value` に state を渡し、`onChange` で state を更新します。`value` と `onChange` は、必ず組で書きます。この形の入力欄を、**制御された入力欄**と呼びます。

`react/app/src/components/EntryForm.tsx`（77〜85行目）

```tsx
        <label>
          金額
          <input
            inputMode="numeric"
            autoComplete="off"
            value={amount}
            onChange={(event) => setAmount(event.target.value)}
          />
        </label>
```

`amount` は、27 行目の `const [amount, setAmount] = useState("");` で作った state です。図0-10 は、文字を打ってから、入力欄に表示されるまでの順です。

![左に画面の金額の欄、右に EntryForm の state の amount。上の矢印は左から右へ。① 文字を打つと、onChange に渡した関数が呼ばれる。② その関数が setAmount(event.target.value) で state を更新する。下の矢印は右から左へ。③ EntryForm がもう一度呼ばれ、value={amount} で、新しい amount が欄に表示される。](images/R00-controlled.svg "図0-10 打った文字は、state を通って欄に表示される")

- `onChange` には、文字を打ったときに React が呼ぶ関数を渡しています（渡し方は次の節）。打った後の値は、`event.target.value` で読めます。
- 「追加」を押したときは、入力欄を読み直しません。`handleSubmit` の 46〜49 行目で、state の値（`date`・`amount` など）を `parseEntryForm` に渡します。

チェックボックス（チェック欄）は、`value` の代わりに `checked` を使います。

| 入力欄 | 表示を決める属性 | `onChange` で読む値 | state の最初の値 |
| --- | --- | --- | --- |
| 文字の入力欄 | `value` | `event.target.value` | `useState("")` |
| チェックボックス | `checked` | `event.target.checked`（`true` か `false`） | `useState(false)` |

### イベントには、関数を渡す

**イベントの属性（`onChange`・`onClick` など）には、呼んだ結果ではなく、関数そのものを渡します。** React は、イベントが起きたときに、その関数を呼びます。この関数を**イベントハンドラ**と呼びます（この講座では「イベントの処理」とも書きます）。

`react/app/src/components/EntryItem.tsx`（18〜20行目）

```tsx
      <button className="remove" onClick={() => onRemove(entry.id)}>
        削除
      </button>
```

| 書き方 | 渡しているもの | `onRemove` が呼ばれるとき |
| --- | --- | --- |
| `onClick={() => onRemove(entry.id)}` | 関数 | クリックしたとき |
| `onClick={onRemove(entry.id)}`（間違い） | 呼んだ結果 | 表示するとき（クリックの前） |

- `{ }` の中の式は、表示するとき（コンポーネントの関数が呼ばれたとき）に計算されます。引数を渡したいときは、アロー関数で包みます。
- アロー関数は、その行の `entry` を覚えています（本編第3章）。どの明細のボタンかは、`entry.id` で伝わります。

### データの流れ：親は値と関数を渡し、子は関数を呼ぶ

**複数のコンポーネントが使う state は、その共通の親に置きます。** 1 つのコンポーネントしか使わない値は、そのコンポーネントに置きます。

- 明細は、絞り込み・集計・一覧の 3 つが使うので、この 3 つに共通の親の `App` に置いてあります。
- 入力途中の値（日付・金額・メモなど）は、`EntryForm` だけが使うので、`EntryForm` の state です（`EntryForm.tsx` の 26〜30 行目に、`useState` が 5 つ並んでいます）。
- フォームの種別と入力エラーは例外で、`EntryForm` しか使いませんが、`App` の state にあります。DOM 版の `AppState` と `state.ts` を、そのまま使うためです。

props で値を渡せるのは、親から子への向きだけです。子から親へは、props で受け取った関数を呼んで知らせます。

`react/app/src/App.tsx`（97〜106行目）

```tsx
      <section className="panel">
        <h2>集計</h2>
        <FilterBar entries={state.entries} filter={state.filter} onFilterChange={handleFilterChange} />
        <Summary entries={visibleEntries} />
      </section>

      <section className="panel">
        <h2>明細</h2>
        <EntryList entries={visibleEntries} onRemove={handleRemove} />
      </section>
```

図0-11 は、アプリ全体のデータの流れです。まず、月の絞り込みを変えたときの青い線（①〜③）だけを追います。関数を受け取るほかの子も、同じ形です。

![上に App があり、state として明細・絞り込みの条件・分類の一覧・フォームの種別・入力エラーを持つ。visibleEntries は絞り込んだ後の明細。その下に 4 つの子がある。EntryForm は state.formKind・state.categories・state.formErrors を受け取り、onKindChange・onAdd・onErrors を呼ぶ。EntryForm は、入力途中の値を自分の state に持つ。FilterBar は state.entries と state.filter を受け取り、onFilterChange を呼ぶ。onFilterChange は App の handleFilterChange。青い線は、月の絞り込みを変えたときの道。① 月を選ぶと、FilterBar が onFilterChange を呼ぶ。② handleFilterChange が state を更新する。③ 新しい state.filter が、props で FilterBar に届く。Summary は visibleEntries を受け取る。EntryList は visibleEntries と onRemove を受け取り、onRemove を EntryItem へそのまま渡す。EntryList の下に EntryItem があり、entry と onRemove を受け取り、「削除」を押すと onRemove を呼ぶ。下向きの矢印は props で渡す値、上向きの矢印は子が呼ぶ props の関数。](images/R05-props-flow.svg "図0-11 親から子へは値、子から親へは関数の呼び出し")

青い線を、コードで読みます。

- ① `FilterBar` は、月の選択欄が変わると、`onFilterChange` を呼びます（下の `FilterBar.tsx`）。
- ② `App` の `handleFilterChange` が動き、state を更新します（下の `App.tsx`）。
- ③ 再レンダーで、新しい `state.filter` が props で `FilterBar` に届き、選択欄の表示が変わります。集計と一覧も、絞り込んだ後の明細（`visibleEntries`）が変わるので、表示が変わります。

`react/app/src/components/FilterBar.tsx`（26行目）

```tsx
        <select value={filter.month} onChange={(event) => onFilterChange({ month: event.target.value })}>
```

`react/app/src/App.tsx`（71〜73行目）

```tsx
  function handleFilterChange(changes: Partial<Filter>): void {
    setState((prev) => setFilter(prev, changes));
  }
```

- `Partial<Filter>` は、`Filter` のどのプロパティも省略できる型です。変えたいプロパティだけを書いたオブジェクトを渡せます（`{ month: "2026-11" }` など。本編第8章）。
- 名前には慣習があります。親が作る関数は `handle〜`、props の名前は `on〜` と付けます。
- `setState` そのものは、子に渡しません。渡すのは、「絞り込みを変える」のように、してほしいことを表す関数です。子は、state の形や更新のしかたを知らずに済みます。

> **DOM 版では**
> 状態は `main.ts` の変数 `state` 1 つで、`main.ts` のどのイベントの処理からも読めました。React 版では、明細や絞り込みの state を更新するのは `App` だけです。

### 計算できる値は、state に入れない

**state に入れるのは、元になる値だけです。** 元の値から計算できる値は、state に入れずに、コンポーネントが呼ばれるたびに計算します。

`react/app/src/App.tsx`（79行目）

```tsx
  const visibleEntries = filterEntries(state.entries, state.filter);
```

- 絞り込んだ後の明細、合計、収支は、どれも state にありません（`App` の state にあるものは、図0-11 の `state` の枠に並んでいます。`visibleEntries` は、その枠の外です）。
- 元の値が変われば、再レンダーで計算もやり直されます。計算した値を別の state に持つと、片方だけを更新し忘れて、画面と食い違います。

## 問題 3：`onChange` を消した入力欄

金額の欄は、要点 3 の「入力欄の値は、state が持つ」の抜粋のとおりです。`amount` は `EntryForm` の state で、最初の値は `""` です。

改修用フォルダ `react/exercises/R04-form/` の `src/components/EntryForm.tsx` から、83 行目（`onChange` の行）を消したとします。

1. 画面で、金額の欄に `500` と打つと、欄には何が表示されますか。
2. 日付を入れ、金額の欄に `500` と打ってから「追加」を押すと、明細は追加されますか。

予測を書いたら、`npm run dev R04` で起動して試せます。試した後は、`EntryForm.tsx` を `git restore react/exercises/R04-form/src/components/EntryForm.tsx` で戻します。

<details>
<summary>答えと解説</summary>

1. **何も表示されません。** 打っても、欄は空のままです。
2. **追加されません。** 「金額は 1 以上の整数で入力してください」と表示されます。`amount` が `""` のままなので、検証には空の文字列が渡ります。

`value={amount}` は、最初の値ではありません。「この欄には、いつも `amount` の値を表示してください」という注文です。`amount` は `""` のまま変わらないので、打った文字は消えて `""` に戻ります。Console には、`onChange` がないという警告が、赤い行で出ます。

![上は「明細を追加する」の区画。金額の欄は、500 と打っても空のまま。下は開発者ツールの Console で、赤い行に You provided a `value` prop to a form field without an `onChange` handler. という警告が出ている。](images/R00-readonly.svg "図0-12 onChange のない入力欄と、Console の警告")

> **HTML では**
> `<input value="500">` の `value` は、最初に表示する値です。その後は、打った文字を入力欄が自分で持ちます。

</details>

## 改修 3：フォームに「固定費」のチェック欄を足す

支出の明細に、固定費（家賃や定期券など、毎月決まって出ていくお金）かどうかを入力できるようにします。チェックを入れて追加した支出は、一覧に「交通費（固定費）」のように表示されます。

改修用フォルダは `react/exercises/R04-form/`（章ID は `R04`）です。型・検証・保存・表示の側（`types.ts`・`validate.ts`・`storage.ts`・`format.ts`）には、固定費の項目 `fixed` を足してあります（実践編の固定費の改修を終えた状態です）。足りないのは、フォームのチェック欄です。今は、`EntryForm.tsx` の 47 行目で、いつも `fixed: false` を渡しています。

![「明細を追加する」の区画と「明細」の区画。フォームの分類の右に、「固定費」のチェック欄がある（直した後）。チェックを入れて追加した支出は、明細の一覧に「食費（固定費）」と表示される。チェックを入れなかった支出は「食費」のまま。](images/R00-fixed-form.svg "図0-13 フォームの「固定費」のチェック欄")

**進め方**

#### チェック欄を表示する

1. この改修の画面を起動する
   - 問題 3 で起動したままなら、その画面を読み込み直して使います
   ```sh
   npm run dev R04
   ```
   - **こうなれば OK**：家計簿の画面が表示される
2. `react/exercises/R04-form/src/components/EntryForm.tsx` に、固定費の state と、チェック欄を足す
   - 先に、`useState` の並びの最後に、名前が `fixed`、最初の値が `false` の state を足します（更新する関数は `setFixed`）
   - 次に、チェック欄を書きます。チェック欄は `<input type="checkbox" checked={fixed} onChange={…} />` の形にし、`onChange` で `event.target.checked` を読みます（要点の「入力欄の値は、state が持つ」の表）
   - チェック欄は `<label>` で囲み、`<label>` の中の最初に「固定費」と書きます。ほかの欄と同じ形です
   - 置く場所は、メモの `<label>` のすぐ上です。分類と入金元を出し分けている三項演算子の、外側に足します
   - 支出のときだけ表示します。`{kind === "expense" && (…)}` の形を使います（JSX の中の式なので、全体を `{ }` で囲みます。`条件 && A` は問題 1。`kind` は、フォームの種別です）
   ```sh
   npm test R04
   ```
   - テストが調べるのは、欄の表示だけです。追加した明細に反映されるかは、手順 4 から画面で見ます
   - **こうなれば OK**：「テスト: OK」
3. 画面で、チェック欄を押す
   - チェックを入れたまま、フォームの種別を「収入」にし、「支出」に戻します
   - 欄が画面から消えても、チェックの有無は `EntryForm` の state（`fixed`）に残っています
   - **こうなれば OK**：押すたびにチェックが付いたり外れたりし、収入にすると欄が消え、支出に戻した後もチェックが付いている

#### 明細に反映する

4. `handleSubmit` で、`parseEntryForm` に渡している `fixed: false` を、state の値に変える
   - 同じ分類で、チェックを入れた支出と、チェックを外した支出を 1 件ずつ追加します
   - 追加の後にチェックを外す処理は、まだありません（手順 5 で書きます）。2 件目の前に、自分でチェックを外します
   - **こうなれば OK**：「（固定費）」が付くのは、チェックを入れた支出だけ
5. 追加の後、チェックを外した状態に戻す
   - ほかの欄を空に戻している所（`setMemo("");` のすぐ下）に、1 行足します
   - **こうなれば OK**：チェックを入れて追加すると、追加の後、チェックが外れている
6. この改修の画面を読み込み直す
   - [ ] 手順 4 で付いた「（固定費）」の表示が残っている

#### 仕上げる

7. 画面を `Ctrl` + `C` で止め、型チェックとテストを実行する
   ```sh
   npm run check R04
   ```
   - **こうなれば OK**：「型チェック: OK」「テスト: OK」
8. 自分の変更を差分で読む
   ```sh
   git diff react/exercises/R04-form
   ```
   - **こうなれば OK**：`EntryForm.tsx` の 1 つのファイルだけが表示され、変わった行が、固定費の state・チェック欄・送信のときに渡す値・送信の後に外す行だけ
   - 読んだら、コミットします
   ```sh
   git add react/exercises/R04-form
   git commit -m "React 編 改修: 固定費のチェック欄を足す"
   ```

**テストで確かめるもの**

| 表示するもの | 画面の HTML |
| --- | --- |
| 種別が支出の `EntryForm` | 分類の欄とメモの欄の間に、固定費の欄の `<label>固定費<input type="checkbox"/>` と `</label>` の 2 行がある |
| 種別が収入の `EntryForm` | 「固定費」を含まない |

<details>
<summary>ヒント 1：どこを見ればよいか</summary>

- state の並び：`EntryForm.tsx` の 26〜30 行目
- 入力欄の形：メモの欄（103〜106行目）
- 支出のときだけ表示する形：`EntryList.tsx` の 18 行目の `条件 && <タグ>`
- 欄を空に戻している所：`handleSubmit` の 55〜59 行目

</details>

<details>
<summary>ヒント 2：書き出し</summary>

- state：`const [fixed, setFixed] = useState(false);`
- チェック欄：`<input type="checkbox" checked={fixed} onChange={(event) => setFixed(event.target.checked)} />`

</details>

<details>
<summary>テストや画面がうまくいかないとき</summary>

| 表示 | よくある原因 |
| --- | --- |
| チェック欄を押しても、チェックが付かない。Console に ``You provided a `checked` prop to a form field without an `onChange` handler.`` | `checked` だけを書いて、`onChange` を書いていません |
| チェックが付くが、もう一度押しても外れない（テストは合格する）。型チェックで `Argument of type 'string' is not assignable to parameter of type 'SetStateAction<boolean>'.` | `event.target.value` を渡しています。チェックボックスは `event.target.checked` を使います |
| テストで、ファイルの名前の行（`EntryForm.test.ts` など）が `✖` になり、`'test failed'` とだけ出る。型チェックで `JSX expressions must have one parent element.` | 三項演算子の `( )` の中に、`<label>` を 2 つ並べています。隣り合うタグは、そのままでは 1 つの値になりません。チェック欄は、三項演算子の外側（メモの `<label>` の上）に足します |
| テストで、`+` の行に `<input type="checkbox" value="false"/>` が出る。型チェックで `Type 'boolean' is not assignable to type 'string \| number \| readonly string[] \| undefined'.` | `value={fixed}` と書いています。チェックボックスは `checked={fixed}` です |
| テスト「収入のとき、固定費のチェック欄を表示しない」が `✖` | 条件を付けずに、チェック欄を足しています。支出のときだけ表示します |
| テストの `+` の行に `kind === &quot;expense&quot; &amp;&amp; (` と出る。画面にも、この式が文字のまま出る | 条件の式を `{ }` で囲んでいません。JSX の中の式は、`{kind === "expense" && (…)}` のように `{ }` の中に書きます |
| テスト「分類の欄とメモの欄の間に、固定費のチェック欄を表示する」で、`+` の行と `-` の行に、同じ内容の行（メモの欄など）が出る | チェック欄を置く場所が違い、欄の並ぶ順番がずれています。分類・入金元の欄の後、メモの欄の前に置きます |
| テストは合格するが、チェックを入れて追加しても「（固定費）」が付かない | `handleSubmit` の `fixed: false` を、state の値に変えていません |

表示の読み方は、[つまずき集](../../troubleshooting.md) にあります。

</details>

解答例：[react/solutions/R04-form/src/components/EntryForm.tsx](../solutions/R04-form/src/components/EntryForm.tsx)

---

## 要点 4：エフェクト

### エフェクト：画面を表示した後に動かす処理

**エフェクトは、`useEffect` に渡した関数です。React が、更新を画面に反映した後に呼びます。** 保存や通信のように、React の外にあるものとやり取りする処理（**副作用**）を書きます。

`react/app/src/App.tsx`（27〜30行目）

```tsx
  // 明細が変わったら保存する
  useEffect(() => {
    saveEntries(state.entries);
  }, [state.entries]);
```

エフェクトをいつ動かすかは、2 つ目の引数の `[state.entries]` で決めます（この節の後半で読みます）。

コンポーネントの関数は、props と state から JSX を作って返すだけにします。保存をその中で直接呼ぶと、再レンダーのたびに動きます。入力エラーも `App` の state なので、「追加」を押して入力エラーが出ただけのときにも保存してしまいます。副作用を書く場所は、何をきっかけに動かしたいかで決めます。

| きっかけ | 書く場所 | 例 |
| --- | --- | --- |
| 表示したとき、state が変わったとき | エフェクト | 明細が変わったら保存する、ページを開いたら分類を読み込む |
| 利用者の操作 | イベントの処理（`onClick` などに渡した関数） | 「追加」を押したら入力を検査して、明細を足す |

保存をエフェクトに書くと、追加でも削除でも、明細が変われば、この 1 か所で保存できます。

2 つ目の引数の配列を、**依存配列**と呼びます。React は、依存配列の値を前回の値と、state と同じ比べ方（要点 2）で比べ、1 つでも違えばエフェクトを動かします。最初に表示したときは、比べる相手がないので、必ず動かします。

| 依存配列 | エフェクトが動くとき |
| --- | --- |
| `[state.entries]` | 最初に表示したときと、`state.entries` が前と違うものになったとき |
| `[]`（空） | 最初に表示したときだけ（その後の更新では動かない） |
| 書かない | このコンポーネントが呼ばれて、画面に反映されるたび |

- **依存配列には、エフェクトの中で使っている props や state と、それらから計算した変数を、使っている形のまま書きます。** 上のエフェクトが使っているのは `state.entries` なので、`[state]` ではなく `[state.entries]` です。書き忘れは、リンター（`npm run lint 章ID`）が警告します。
- `setState` と、`import` した関数（`saveEntries` など）は、依存配列に書きません。`App` が何回呼ばれても同じものなので、比べる意味がありません。

> **DOM 版では**
> `update` の中で、`if (next.entries !== state.entries)` と自分で比べてから、`saveEntries` を呼んでいました。React 版では、「何が変わったら動かすか」を依存配列に書き、比べるのは React に任せます。

### 開発中は、関数とエフェクトが 2 回動くことがある

**開発中（`npm run dev` の画面）は、コンポーネントの関数と、最初に表示したときのエフェクトが、2 回ずつ動きます。** `main.tsx` で、`App` を `<StrictMode>` で囲んでいるためです。`<StrictMode>` は、開発中だけ、関数を余分に 1 回動かす React の部品です。2 回動くと結果が変わる書き方（コンポーネントの関数の中で、外の変数や配列を書き換えるなど）に、気づきやすくなります。

| | 開発中の回数 |
| --- | --- |
| コンポーネントの関数の呼び出し | 2 回ずつ（最初の表示でも、再レンダーでも） |
| 最初に表示したときのエフェクト | 2 回 |
| 依存配列の値が変わったときのエフェクト | 1 回 |
| ボタンを 1 回押したときの処理（`handleAdd` など） | 1 回（「追加」を 1 回押して増える明細は、1 件） |

関数やエフェクトの中に書いた `console.log` は、呼ばれた回数だけ出ます。

## 問題 4：保存のエフェクトは、いつ動くか

完成版の `App.tsx` の 29 行目の上に、`console.log("保存した");` が書いてあるとします。

```tsx
  useEffect(() => {
    console.log("保存した");
    saveEntries(state.entries);
  }, [state.entries]);
```

予測には、`react/app/src/state.ts` の `setCategories`・`addEntry`・`setFilter` が返すオブジェクトを使います。次のとき、Console に「保存した」は何行出ますか。

1. ページを開いてから、分類の選択肢が出るまで（分類の読み込みが終わると、`setCategories` で作った state に更新します）
2. 明細を 1 件追加したとき
3. 「集計」の種別を「支出」に変えたとき

<details>
<summary>答えと解説</summary>

1. **2 行**。最初に表示したときに動きます。開発中なので、この 1 回が 2 回になります。分類の読み込みが終わると `App` がもう一度呼ばれますが、`state.entries` は前と同じ配列なので、エフェクトは動きません。
2. **1 行**。`addEntry` が新しい配列を作るので、`state.entries` が前と違うものになります。
3. **0 行**。`setFilter` が作る新しい state でも、`entries` は前と同じ配列です。

依存配列は `[state.entries]` なので、`state.entries` の列が「新しい」の行で、エフェクトが動きます。

| 操作 | `state` | `state.entries` | `state.filter` | 保存のエフェクト |
| --- | --- | --- | --- | --- |
| 最初に表示する | （比べる相手がない） | （比べる相手がない） | （比べる相手がない） | 動く（開発中は 2 回） |
| 分類の読み込みが終わる | 新しい | 前と同じ | 前と同じ | 動かない |
| 明細を 1 件追加する（`addEntry`） | 新しい | 新しい | 前と同じ | 動く |
| 「集計」の種別を変える（`setFilter`） | 新しい | 前と同じ | 新しい | 動かない |

改修 4 の手順 6 で、画面でも答え合わせします。

![開発者ツールの Console を 3 つ並べた図。ページを開いたときは「保存した」が 1 行で、左に回数の 2。明細を 1 件追加したときは 1 行。「集計」の種別を変えたときは、何も出ない。](images/R00-save-log.svg "図0-14 操作ごとの、Console の「保存した」の行数")

</details>

## 改修 4：明細が保存されない不具合を直す

改修用フォルダ `react/exercises/R06-effects/`（章ID は `R06`）の家計簿について、利用者から次の報告がありました。

- 明細を追加しても、ページを読み込み直すと消えている。
- 明細を削除しても、ページを読み込み直すと戻っている。

手順 2 では、1 つ目の報告を試します。2 つ目は、直した後の手順 7 で見ます。

**進め方**

#### 症状を見る

1. この改修の画面を起動する
   ```sh
   npm run dev R06
   ```
   - この改修用フォルダには、固定費の項目がありません。改修 3 と同じブラウザ・同じアドレスで開くと、改修 3 の明細が出ますが、「（固定費）」の印は消えます
   - **こうなれば OK**：家計簿の画面が表示される
2. 明細を 1 件追加し、ページを読み込み直す
   - **こうなれば OK**：追加した明細が、消えている

#### 原因を探す

3. リンターを実行し、警告を読む
   - この不具合は、型チェックとテストでは見つかりません（どちらも「OK」のままです）。依存配列の書き忘れを見つけるのは、リンターです
   - 指している行と、`missing dependency` の後ろの名前を見ます
   ```sh
   npm run lint R06
   ```
   - **こうなれば OK**：どのエフェクトの依存配列に、何が足りないのかを言える
4. そのエフェクトが、今の依存配列だといつ動くかを考える
   - 要点の「エフェクト」の、依存配列の決まりを当てはめます
   - **こうなれば OK**：明細を追加しても保存されない理由を、自分の言葉で言える

#### 直す

5. 依存配列を直す
   - 警告の `help` は、足りない値を依存配列に足すか、依存配列をなくすかの 2 つを挙げています。このエフェクトを「いつ動かしたいか」（問題 4）に合うほうを選びます
   - 依存配列をなくすと、`App` が再レンダーされるたびに保存します（要点 4 の表）。リンターの警告は消えますが、明細が変わっていないときにも保存します
   ```sh
   npm run lint R06
   ```
   - **こうなれば OK**：「lint: OK（警告はありません）」
6. 保存のエフェクトの 1 行目に `console.log("保存した");` を足し、エフェクトが動く回数を画面で見る
   - ページを読み込み直してから数えます
   - 同じ表示が続くと、Console は 1 行にまとめて、行の左に回数（`2` など）を出します。そのときは、その回数を数えます
   - [ ] ページを開いてから、分類の選択肢が出るまで
   - [ ] 明細を 1 件追加したとき
   - [ ] 「集計」の種別を変えたとき
   - **こうなれば OK**：3 つの回数が、問題 4 の答えと合っている
7. 足した `console.log` を消し、画面で次を 1 つずつ試す
   - [ ] 明細を追加し、ページを読み込み直しても、残っている
   - [ ] 明細を削除し、ページを読み込み直しても、戻らない

#### 仕上げる

8. 画面を `Ctrl` + `C` で止め、型チェックとテスト、リンターを実行する
   - 直す前から「テスト: OK」と出ます。直せたかは、手順 6・7 の画面で判断します
   ```sh
   npm run check R06
   npm run lint R06
   ```
   - **こうなれば OK**：「型チェック: OK」「テスト: OK」「lint: OK（警告はありません）」
9. 自分の変更を差分で読む
   ```sh
   git diff react/exercises/R06-effects
   ```
   - **こうなれば OK**：`App.tsx` の 30 行目の、依存配列の 1 行だけが変わっている（`console.log` や、問題で書き換えた行が出たら、消してから、もう一度見る）
   - 読んだら、コミットします
   ```sh
   git add react/exercises/R06-effects
   git commit -m "React 編 改修: 保存の不具合を直す"
   ```

<details>
<summary>ヒント 1：どこを見ればよいか</summary>

- リンターが指すエフェクト：`App.tsx` の 28〜30 行目の、保存のエフェクト

</details>

<details>
<summary>ヒント 2：書き出し</summary>

- 原因：保存のエフェクトの依存配列が `[]` なので、最初に表示したときにしか動きません。明細を追加・削除しても、保存されません。
- 直し方：30 行目の `}, []);` を、`}, [state.entries]);` に変えます。エフェクトの中で使っている値を、そのまま依存配列に書きます。

</details>

<details>
<summary>画面やリンターがうまくいかないとき</summary>

| 表示 | よくある原因 |
| --- | --- |
| リンターは「lint: OK」だが、手順 6 で、種別を変えたときにも「保存した」が出る（ページを開いたときも 3 行出る） | 依存配列を消したか、`[state]` にしています。保存はされますが、明細が変わっていないときにも動きます。`[state.entries]` にします |
| 画面が真っ白になる。リンターで `unnecessary dependency: entries`。型チェックで `Cannot find name 'entries'.` | `[entries]` と書いています。明細の配列は、`state.entries` です |
| 手順 6 で、ページを開いたときの「保存した」が 2 行より多い | ファイルを保存した直後は、画面が自動で読み込み直され、その分も出ます。ページを読み込み直してから数えます |

</details>

解答例：[react/solutions/R06-effects/src/App.tsx](../solutions/R06-effects/src/App.tsx)

---

## チェックリスト

- [ ] `setState` に渡したものが、前の state と同じオブジェクトか、新しいオブジェクトかで、画面がどうなるかを説明できる
- [ ] `value` だけを書いて `onChange` を書かない入力欄が、どう動くかを説明できる
- [ ] 保存のエフェクトが動くかどうかを、`state.ts` の関数が返す `entries` から判断できる

## 詳しく学ぶ

React 編と、この講座は、ここまでです。実務の React のコードで出会う、この講座で扱っていない道具（ページを切り替える仕組み、React を土台にしたフレームワークなど）の名前と役割は、[ツール一覧](../../tools.md) にあります。

**公式ドキュメント**（React の公式ドキュメントの日本語版）では、各要点を、例を変えて詳しく読めます。

- 要点 1（JSX とコンポーネント）：[JSX でマークアップを記述する](https://ja.react.dev/learn/writing-markup-with-jsx)、[JSX に波括弧で JavaScript を含める](https://ja.react.dev/learn/javascript-in-jsx-with-curly-braces)、[コンポーネントに props を渡す](https://ja.react.dev/learn/passing-props-to-a-component)、[条件付きレンダー](https://ja.react.dev/learn/conditional-rendering)、[リストのレンダー](https://ja.react.dev/learn/rendering-lists)
- 要点 2（state）：[state：コンポーネントのメモリ](https://ja.react.dev/learn/state-a-components-memory)、[state はスナップショットである](https://ja.react.dev/learn/state-as-a-snapshot)、[一連の state の更新をキューに入れる](https://ja.react.dev/learn/queueing-a-series-of-state-updates)、[state 内の配列の更新](https://ja.react.dev/learn/updating-arrays-in-state)
- 要点 3（フォームとデータの流れ）：[イベントへの応答](https://ja.react.dev/learn/responding-to-events)、[`<input>`](https://ja.react.dev/reference/react-dom/components/input)、[コンポーネント間で state を共有する](https://ja.react.dev/learn/sharing-state-between-components)、[state 構造の選択](https://ja.react.dev/learn/choosing-the-state-structure)
- 要点 4（エフェクト）：[エフェクトを使って同期を行う](https://ja.react.dev/learn/synchronizing-with-effects)

公式ドキュメントでは、コンポーネントを最初に表示することを「初回レンダー」や「マウント」とも呼びます。

**React 編 詳細版**（7 章）では、このページの要点を、DOM 版と見比べながら、問題を解いて詳しく読みます。読むかどうかは任意です。第3〜6章の改修は、このページの改修と同じものなので、飛ばして構いません。

- [第1章 全体像と JSX の入口](R01-overview.md)、[第2章 コンポーネントと props](R02-components.md)、[第3章 状態と再レンダー](R03-state.md)、[第4章 イベントとフォーム](R04-form.md)、[第5章 データの流れと集計](R05-flow.md)、[第6章 副作用](R06-effects.md)、[第7章 変更を読む・総合](R07-changes.md)
