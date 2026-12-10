---
title: "Next.js API を Hono v5 + Vercel で切り出す — 2 つのハマりポイント込み"
tags: ["Next.js", "TypeScript", "Vercel", "個人開発", "API"]
published: true
qiita_id: "8df44bac4399f39f3cfb"
qiita_url: "https://qiita.com/Cosoado/items/8df44bac4399f39f3cfb"
---

> Cosoado Lab Blog 同時掲載予定: https://cosoado-lab.com/blog/hono-vercel-edge-api-split/

## TL;DR

- Hono v5（2025 年 12 月リリース）で `hono/vercel` が廃止。`@hono/vercel` を別途インストールする
- Vercel Edge Functions は 2026 年に deprecated。`export const runtime = 'edge'` は書かない
- マウントポイントは `app/api/[[...route]]/route.ts` の 1 ファイルで済む

## Route Handler が重くなった話

NetaPair のメイン生成 API が、先月から Cold Start で 4 秒を超えるようになった。グラフを見て「なんでこんなに遅い」と思いながら p95 を確認したら 3.8 秒。リクエスト数が 5,000 req/日を超えたあたりから悪化していた。最初は Vercel の Hobby プランの制限かと思っていた。

違った。Route Handler に sharp（画像処理）と OpenAI SDK を全部突っ込んでいたせいで、lambda の bundle サイズが肥大化していた。これを Hono で別パスに切り出せば bundle を分けられる。そう思って移行を始めた。

ハマりポイントが 2 箇所あった。その記録。

## 基本構成（2026 年現在）

Next.js App Router の場合、Hono をマウントする場所は `app/api/[[...route]]/route.ts` の 1 ファイルだけ。

```bash
npm install hono @hono/vercel
```

```ts
// app/api/[[...route]]/route.ts
import { Hono } from 'hono'
import { handle } from '@hono/vercel'

const app = new Hono().basePath('/api')

app.get('/ping', (c) => c.json({ ok: true }))

app.post('/generate', async (c) => {
  const { prompt } = await c.req.json<{ prompt: string }>()
  // 重い処理はここだけに集める
  return c.json({ result: 'generated' })
})

export const GET = handle(app)
export const POST = handle(app)
```

`handle` を各 HTTP メソッドに export するだけ。既存の Route Handler と共存できるので、全部まとめて移行しなくていい。

## ハマりポイント 1: `hono/vercel` が v5 で消えた

CHANGELOG を読まずに `npm install hono@latest` した。`import { handle } from 'hono/vercel'` が `Module not found` になった。ちゃんと読め（自分）。

Hono v5（2025-12-08 リリース）では、ランタイムアダプターが本体から全面分離された。`hono/vercel` → `@hono/vercel` として別パッケージ化されている。

```diff
- import { handle } from 'hono/vercel'
+ import { handle } from '@hono/vercel'
```

`@hono/vercel` は v4.13.9 以降でも動くので、v5 本体を上げる前に先に移行しておける。

v5 のほかの破壊的変更:

- ESM 専用化（Node.js 22.12 以上が必要）
- `hono/bun` → `@hono/bun` など runtime adapter の全面分離
- パッケージサイズが v4 比で約 46% 減（CommonJS ビルド廃止による）

詳細は [Hono v5.0.0 リリースノート](https://github.com/honojs/hono/releases/tag/v5.0.0) に移行ガイドがある。

## ハマりポイント 2: Edge Functions はもう deprecated

古い記事を参考にしていたら、こういう行が混ざっていた。

```ts
export const runtime = 'edge' // ← 2026 年はこれを書かない
```

入れた。動かなかった。調べたら Vercel が Edge Functions を 2026 年に deprecated にしていた。なんで。

デフォルトの Node.js ランタイム（Vercel Functions）で動かすのが正しい対応。2024〜2025 ころの記事には「Edge を指定すると速くなる」という文脈でこの 1 行が頻出する。移行目的で検索するとそういう記事に当たりやすい。

## 移行の結果

bundle から sharp と OpenAI SDK を別ファイルに追い出したことで Cold Start が 4 秒 → 1.3 秒になった。正確には Hono 自体の効果より bundle 分離の効果の方が大きい。副産物として、ルーティングが宣言的になって認証ミドルウェアを使い回しやすくなった。

## まとめ

- `@hono/vercel` を別途インストールする（`hono/vercel` は v5 で廃止）
- `export const runtime = 'edge'` は書かない（Vercel Edge Functions は deprecated）
- パフォーマンス改善は「Hono を使う」より「何を切り出すか」の方が効く

参照: [Hono v5.0.0 リリースノート](https://github.com/honojs/hono/releases/tag/v5.0.0)
