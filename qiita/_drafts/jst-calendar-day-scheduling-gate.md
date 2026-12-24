---
title: "週1投稿が数分差でスキップされる：JavaScript で JST の暦日差に直した投稿ゲート"
tags: ["JavaScript", "GitHubActions", "自動化", "CI", "個人開発"]
published: false
qiita_id:
qiita_url:
---

> Cosoado Lab Blog 同時掲載予定: https://cosoado-lab.com/blog/jst-calendar-day-scheduling-gate/

「前回の公開から 7 日以上空いているか」を `(now - last) / 86400000 >= 7` で判定すると、毎週同じ時刻に動かしていても 6.99 日で弾かれる回が出る。実行が前回の commit より数分早いだけで起きる。週 1 の定期実行に「前回から N 日空ける」ゲートを足している人向けに、JST の暦日差へ直した話を書く。

## 何が起きていたか

このリポジトリには、記事の自動公開を「同一媒体は週 1 本」に制限するゲート `scripts/check-publish-window.mjs` がある。最初の版はこうだった。

```javascript
function daysSince(date, now) {
  return (now - date) / 86400000;
}
```

「記事を追加した commit の時刻」と実行時刻の差が 7 日未満なら SKIP する。素直な実装だと思っていた。

ところが前回の commit は、起動から執筆・レビューを終えた十数分後に打たれる。次の週の起動が少し早ければ、7 日に数分足りない。手元で再現する。前回を `2026-11-26T00:14:26Z`（実際の commit 時刻）、次の実行を `2026-12-03T00:03:00Z`（仮置き）とした。

```javascript
const JST = 9 * 3600000;
const elapsed = (d, n) => (n - d) / 86400000;
const day = d => Math.floor((d.getTime() + JST) / 86400000);
const cal = (d, n) => day(n) - day(d);

const prev = new Date('2026-11-26T00:14:26+00:00');
const now  = new Date('2026-12-03T00:03:00+00:00');
console.log(elapsed(prev, now).toFixed(4), cal(prev, now));
```

```text
6.9921 7
```

経過時間なら 6.9921 日で SKIP、暦日なら 7 日で GO。ちょうど 1 週間後なのに答えが割れる。

## 直し方：JST の通し日番号で引き算する

`Date#getTime()` は UTC 基準のミリ秒を返し、タイムゾーンに依存しない（[Date - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)。確認は MDN のソース [mdn/content](https://github.com/mdn/content/blob/main/files/en-us/web/javascript/reference/global_objects/date/index.md) で行った）。9 時間を足して 1 日（86,400,000 ms）で割り、切り捨てれば JST の日付を表す整数になる。

```javascript
const JST_OFFSET_MS = 9 * 3600000;

function daysSince(date, now) {
  const day = d => Math.floor((d.getTime() + JST_OFFSET_MS) / 86400000);
  return day(now) - day(date);
}
```

表示側の `d.toFixed(1)` も外した。`6.9921.toFixed(1)` は `"7.0"` になるので、「7.0 日なのに SKIP」という読めないログが出ていたため。

足しているのは日付の切れ目を JST に合わせる分だけ。日本は夏時間がないので固定オフセットで足りる。夏時間のある地域なら `Intl.DateTimeFormat` に任せる。

## 落とし穴

### 暦日差は実経過と数時間ずれる

暦日差は実経過とずれる。

```javascript
const c = new Date('2026-11-26T00:01:00+09:00');
const e = new Date('2026-12-02T23:59:00+09:00');
console.log(elapsed(c, e).toFixed(4), cal(c, e));
```

```text
6.9986 6
```

前回が JST 23:50、7 日後が 00:10 なら、実経過 7.0139 日で `cal` は 8。数時間の揺れは出る。「週 1」はスパム判定を避ける保守的な運用値なので許容したが、API のレート制限のような厳密さが要る用途には向かない。

### 境界値の SKIP は、公開が 1 週間ずれる

ゲートが SKIP すると、その週は公開されない。10 月 1 日の履歴には「投稿ウィンドウ待ち」の下書き保存 commit があり、公開は 10 月 8 日だった。この遅れが境界値のせいだと断言できる証拠はログに残っていない。暦日に直した commit（`cb6224c`）に「7.0 日の境界値 SKIP を解消」と書いた、というだけだ。原因を推測で直して、止まらなくなった。

`6.99 日` を入れた単体テストを最初に 1 本書いていれば、そもそも出さずに済んだ。後回しにした私のミス。

### UTC の日付で数えない

JST 補正なしの `Math.floor(t / 86400000)` は UTC の日付になる。毎朝 09:00 JST（00:00 UTC）に動かすと、実行時刻が数分ずれるだけで UTC の日付が前後に振れる。運用する時刻の暦で数える。

## まとめ

- 経過ミリ秒での「N 日空ける」判定は、数分早い実行が N−ε 日で弾かれる
- 運用タイムゾーンの日付を整数にして、その差を取る
- 代償は数時間の揺れ。週次の間隔制御なら収まる
- 6.99 日を入れたテストを最初に書く
