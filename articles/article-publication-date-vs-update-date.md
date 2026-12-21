---
title: "記事の公開日を git の「追加日」で測る：更新コミットに騙されない監視と 3 つの限界"
emoji: "📅"
type: "tech"
topics: ["github", "githubactions", "ci", "cron", "個人開発"]
published: true
---

> Cosoado Lab Blog 同時掲載予定: https://cosoado-lab.com/blog/article-publication-date-vs-update-date/

記事の自動投稿が止まっていないかを見る監視で、「最終公開日」をどう決めるか。`git log -1` の日付を使うと、誤字修正のコミットひとつで時計が巻き戻る。`--diff-filter=A` で「ファイルが追加された日」を取ると、これは防げる。ただし限界が 3 つある。実際に動かしている監視スクリプトと、一時 repo での再現で確かめた。

## 背景：監視が見ているのは「公開日」ではない

`articles/` に置いたファイルが push で公開される。公開日を frontmatter に持たせていないので、監視は git 履歴から日付を推定するしかない。

使っているのは、7 日以内に公開済みなら SKIP する `check-publish-window.mjs` と、10 日超止まると Issue を立てる `check-pipeline-health.mjs`。どちらも最終公開日を同じ関数で出している。

```js
function addedAt(file) {
  const iso = execFileSync(
    'git',
    ['log', '--diff-filter=A', '--format=%aI', '-1', '--', file],
    { cwd: ROOT, encoding: 'utf8' },
  ).trim();
  return iso ? new Date(iso) : null;
}
```

`git log -1` だけなら「最後に触った日」。`--diff-filter=A` を足すと「追加されたコミットの日」になる。`--diff-filter` の A が Added を指すことは、git 公式の diff-options に書いてある（[git diff-options](https://github.com/git/git/blob/master/Documentation/diff-options.adoc)）。

## 更新コミットが混ざると何が起きるか

一時 repo で再現した。下書き → 公開 → 誤字修正の 3 コミットを作る。

```bash
# 11/01 下書き、11/08 に _drafts/ から昇格、11/20 に誤字修正
git log -1 --format=%as -- articles/a.md
git log --diff-filter=A --format=%as -1 -- articles/a.md
git log --follow --diff-filter=A --format=%as -1 -- articles/a.md
```

出力はこうなった。

```text
2026-11-20   ← 最終コミット（誤字修正の日）
2026-11-08   ← --diff-filter=A（昇格した日）
2026-11-01   ← --follow を足すと下書きを書いた日まで遡る
```

公開したのは 11/08 なのに、最終コミットで見ると 11/20 になる。実リポジトリでも起きていた。2026-09-25 に「使用件数 100 件未満のタグをやめる」コミット（`d74e9a0`）で Zenn 記事 6 本の frontmatter を一括で直している。最終コミット日で判定していたら、この 6 本が全部 9/25 公開に見える。実際の最終公開は 9/14 だった。

「更新があった」と「新しく出た」を混ぜると、止まっているのに動いて見える。監視では一番まずい誤りだ。

## 昇格の mv が「追加」になる理由

`articles/_drafts/` でレビューして、100/100 で `articles/` へ `mv` する運用にしている。パスを絞った `git log -- articles/a.md` では、この mv が「追加」に見える。上の 11/08 がそれ。公開日が欲しい用途には合っている。`--follow` は下書きを書いた日まで遡るので、公開判定には付けない。

## 落とし穴 1：履歴が浅いと全部が「今日追加」になる

GitHub Actions の `actions/checkout` は、既定では履歴を 1 コミットしか取らない。README には「Only a single commit is fetched by default」とある（[actions/checkout README](https://github.com/actions/checkout/blob/main/README.md)）。`fetch-depth: 0` で全履歴になる。

浅い clone で同じ再現をした。

```bash
git clone --depth 1 file://$PWD/exp sh && cd sh
git log --diff-filter=A --format=%as -1 -- articles/a.md
```

```text
2026-11-20
```

境界コミットは親を持たないので、含まれるファイルが全部「追加」に見える。11/08 のはずが 11/20 になる。`pipeline-health.yml` に `fetch-depth: 0` を入れているのはこのため。省略するとエラーは出ず、数字だけが静かにずれる。

## 落とし穴 2：初回の一括取り込みで公開日が潰れる

これは今日、自分のリポジトリで表を出して気づいた。`articles/` と `qiita/` の追加日を集計すると、こうなる。

```text
Zenn : 2026-08-19 に 13 本（残りは 8/24 以降に 1 本ずつ）
Qiita: 2026-08-19 に 11 本（残りは 9/05 以降に 1 本ずつ）
```

8/19 のコミット `3c87474` は 41 ファイル・5,736 行の追加で、それ以前に別の場所で書いていた記事を一度に取り込んだ。なぜ 41 ファイルを 1 コミットで入れたのか、過去の自分に聞きたい。TOPIC_BACKLOG.md には `github-actions-cron-replace-mac-launchd` の公開日を 2026-05-28 と書いているのに、git の追加日は 8/19 になる。

監視が使うのは「最新の追加日」だけなので実害はない。ただ「記事ごとの公開日」に流用したら確実に間違える。書いた時点では、そこまで考えていなかった。表を出して初めて、半分近くが同じ日付なのに気づいた。

## 落とし穴 3：ファイルが push されても「公開された」とは限らない

Qiita 側は、投稿後に API が返した ID を frontmatter に書き戻すコミット（`chore: record qiita_id after successful POST`）が積まれる。変更なので `--diff-filter=A` には引っかからない。10 回あり、どれも最終公開日を動かしていない。

逆に、監視が見られないものもある。Zenn が実際に公開したか（push しても連携が失敗したら検知できない）と、`published: false` のまま `articles/` に置いたファイル（追加日として数えられる）。後者は frontmatter まで読めば防げる。前者は外から公開ページを叩くしかない。この監視が測っているのは「repo に出した日」で、読者に届いた日ではない。

## 日付を直しても、止まった原因は直らない

今日 `check-pipeline-health.mjs` を走らせると、Zenn は「最終公開 2026-11-16 / 35 日経過」と正しく報告した。Issue #7 は 10/14 に立って今も open で、本文の日数だけが書き換わっていく。測り方は合っていても、止まった理由は別に調べるしかない。

## まとめ

- 最終公開日は `git log --diff-filter=A -1 -- <file>` で取る。更新コミットでは動かない
- `--follow` は付けない。付けると下書きを書いた日まで遡る
- CI では `fetch-depth: 0`。浅いと全ファイルが境界コミットで追加扱いになる
- 一括取り込みの日付は公開日ではない。個別の公開日に使うなら補正が要る
- repo に出た日と、読者に届いた日は別物。後者は外から確認するしかない

次回は、この監視が拾った「ネタ切れで止まる」問題を扱う。残数を数える処理と補充する処理を分けた理由を書く。

---

関連:

- SparMate: https://sparmate.cosoado-lab.com
- NetaPair: https://netapair.cosoado-lab.com
- BoardLink: https://boardlink.cosoado-lab.com
- Cosoado Lab: https://cosoado-lab.com
