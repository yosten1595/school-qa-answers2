# Q19. TypeScriptの型安全性

## 問題

型のメリットと、AIコードレビュー時の利点を説明してください。

## 回答

TypeScriptは、コードを実行する前に型を決めてから確かめるという、静的型付けをします。そのため、コードを書いた後、実行する前に、コードが合っているかどうかを確かめられる安全性を持ちます。例えば、いいね数の `likeCount` を `likesCount` と書き間違えた場合、型のないJavaScriptではエラーが出ず、実際に実行した時に人が画面を見て初めて気づきます。TypeScriptでは、型チェックで赤線が引かれるので、初めに気づくことができます。また、型を見れば、データにどんな値が入っているかが分かるので、後から読み返す時にもコードが読みやすくなります。

AIコードレビュー時には、スペルミスなどの名前や型の間違いに型チェックが先に気づいてくれるので、開発者やAIは、型チェックでは気づかないところに注目できます。例えば、他人の投稿を削除するなどの不要な権限がついていないかといったセキュリティ面や、一つの変更ですべてが変わるような一元化ができているかといった機能面について検討することができます。

## 理解のメモ

- 静的型付け：実行する前（静的）に型を決めて確かめる。JavaScript は実行してみるまで分からない（動的型付け）。
- `post.likesCount`：JavaScript では `undefined` になり、エラーにならず空欄になるだけ。画面を見た人や利用者が気づくか、気づかれないまま公開される。TypeScript では、書いた瞬間にエディタが「`Post` に `likesCount` はありません」と赤線を出す。
- 型は「このデータには何が入っているか」の説明書。`Post` の型を見れば、`likeCount` は数字、`likedByMe` は true か false だと、動かさなくても分かる。AI も型を読んで、データの形を正しくつかめる。
- AI は、ありそうな名前を書く間違いをしやすい。型チェックがあると、それを機械的に止められる。
- 型チェックが見つけるのは、名前や型の間違い。権限のチェック漏れ（Q4）や、役割の分け方（Q18）のような、意味や設計の間違いは見つけられない。レビューでは、そこに時間を使う。
- `<span>` などの書き方は JSX（画面の部品を書く書き方）で、TypeScript の特徴ではない。
- このアプリ：`frontend/src/api.ts` に `Post` などの型がある。`tsconfig` で `strict: true`（厳しくチェックする）。GitHub に上げるたびに CI が `npm run typecheck`（`tsc -b`）を実行するので、型の間違いは取り込む前に止まる。
- JavaScript・TypeScript は、フロントエンドの機能ではなくプログラミング言語。ブラウザが読めるのは JavaScript だけなので、TypeScript は型チェックのあと JavaScript に変換してから動かす（このアプリでは `tsc` → Vite）。JavaScript は Node.js を使えばバックエンドでも動く。
- JavaScript か TypeScript かの判断材料：アプリの大きさ・使う期間、関わる人数、AI に書かせるか、学ぶ手間、使う道具。今の新しいアプリは、ほとんど TypeScript。AI に実装を任せるなら TypeScript が向く。
- Java と JavaScript は別の言語（名前は1995年に、人気の Java にあやかって付けられた）。JDK・JVM・Jakarta・Javadoc は Java の仲間、JSON は JavaScript の仲間。組み合わせは名前ではなく役割で選ぶ（このアプリ：バックエンドは Java、フロントエンドは TypeScript、間のやりとりは JSON）。
- 型 ＝ 何を入れるか（中身の種類の決まり。`likeCount: number`）。形式 ＝ どう書いて渡すか（書き表し方。JSON の `"likeCount": 5`）。たとえ：履歴書の「年齢の欄には数字」が型、手書き・Word・PDF のどれで出すかが形式。
- JSON は JavaScript のオブジェクトの書き方をもとに作られた。違い：名前の `" "` が必須、関数やコメントは入れられない。`JSON.stringify` でオブジェクト → JSON の文字、`res.json()` で JSON の文字 → オブジェクト（`api.ts`）。
- いいねの流れ：①画面が仮に「6」と表示（楽観的更新）②`POST /api/posts/123/likes`（Cookie 付き、ボディなし）③`LikeController` が URL から投稿 ID、トークンからユーザー ID を取り出す ④`LikeService` が投稿が削除されていないか確かめる ⑤`LikeMapper`（MyBatis）が `#{}` に値を入れて INSERT と `count(*)` を実行 ⑥⑦`{ "likeCount": 6, "likedByMe": true }` を JSON で返す ⑧画面がサーバーの値で上書きする。
- 画面から「6」を送らない理由：書き換えられる（「1000」と送れる）、同時に押されるとずれる。数えるのはサーバー。
- MyBatis が動くのは Mapper の層。Service は Mapper のメソッドを呼んで頼むだけで、SQL を知らない。MyBatis は、同じ名前の SQL を XML から探し、`#{}` に値を入れて DB に送り、結果を Java のデータに詰め直す。
- XML は、JSON と同じくデータを書き表す形式。MyBatis では SQL をしまっておく入れ物として使う。SQL は DB に問い合わせる言語。
- 分類：言語（Java・JavaScript・TypeScript・SQL）、形式（JSON・XML）、道具（Spring Boot・MyBatis・React・Axios・Flyway）、サービス（EC2・RDS・ACM・ALB）。
- `TimelineFeed = 'all' | 'following'` のように、決まった値しか入れられない型も作れる。`'follow'` と書き間違えると、型チェックで止まる。
