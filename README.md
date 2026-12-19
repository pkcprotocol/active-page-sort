# @pkcprotocol/active-page-sort

Bump order for [pkc-js](https://github.com/pkcprotocol/pkc-js) communities where a reply that says `sage` (or any keyword the board picks) does not bump its thread. It is the built-in `active` sort with one extra rule, packaged as a configurable page sort ([pkc-js#73](https://github.com/pkcprotocol/pkc-js/issues/73)) so an imageboard such as 5chan can run the real thing instead of faking it in the UI.

## What it does

A board's catalog shows threads in bump order: the thread with the newest reply is first. On imageboards, a reply whose options say `sage` is a reply that must not bump the thread. This package implements exactly that, on the community side, where the order is decided:

- A thread's **bump time** is the newest of the post's own timestamp and the timestamps of its replies that are **not** no-bump replies.
- A **no-bump reply** is a reply whose content has a whole line equal to one of the configured keywords. The match is exact and case-sensitive: a content of `sage`, or a multi-line content with a line that is exactly `sage`, does not bump. `sage is overused` in prose, `Sage`, `#sage` and ` sage` all bump.
- Replies **under** a no-bump reply still count, at any depth. Someone answering a saged reply bumps the thread as usual.
- A reply the sort's exclusion options drop (by default: removed, deleted, disapproved or pending approval) does not bump the thread, but the present replies under it still do, at any depth: a removed or deleted reply is a **tombstone**, not a cut. This is pkc-js's [Which replies count](https://github.com/pkcprotocol/pkc-js/blob/master/docs/protocol/comment-lifecycle.md#which-replies-count) rule, the one the built-in `active` follows through `lastReplyTimestamp`. A board that turns a flag off (`excludeDeletedComments: "false"`) lets those replies bump again.
- With a **bump limit** set, only a thread's first `bumpLimit` counted replies can bump it. Past the limit the thread stays open and keeps taking replies, but none of them bump it, so it sinks, the imageboard bump limit. Every counted reply counts toward the limit, saged or not, at any depth. "First" is by reply timestamp, ties broken by the reply's CID.
- A saged thread, or one past its bump limit, **sinks, it is never hidden**. The sort ranks, it does not filter.
- With both options unset the sort is plain bump order, identical to pkc-js's built-in `active`.

The sort publishes under the wire key `active` by default, the same key as the built-in, so a UI that already reads `community.posts.pages.active` shows the saged order without any change. The community also publishes what the key means in `community.pageSorts.posts`, including the keyword list, so a UI can tell this sort from the built-in and render a sage marker on matching replies. The owner can publish the sort under another key (see [Choosing the wire key](#choosing-the-wire-key)), so a UI recognises it by what is published under the key, never by the key itself.

The word `sage` appears nowhere in this package. The board supplies its vocabulary through the `noBumpKeywords` option, and its limit through `bumpLimit`.

## How the sorting works

pkc-js regenerates a community's post pages on every publish cycle. For each configured sort it calls the sort file's `score` once per post, higher scores first, equal scores in insertion order. Because this sort declares `requireReplies`, pkc-js hands `score` every descendant of the post as one flat list. pkc-js drops only replies from another community and replies with no CommentUpdate yet; removed, deleted, disapproved and pending replies all arrive, and the sort applies its `exclude*` options to them itself ([pkc-js#407](https://github.com/pkcprotocol/pkc-js/issues/407)). The score is:

```
counted = replies no exclude* option that is on drops (each judged on its own)
within  = counted sorted by (timestamp, cid), the first bumpLimit of them (all of them without a limit)
max(post.timestamp, ...within.filter(not no-bump).map(reply => reply.timestamp))
```

Each reply is judged on its own, so a skipped reply never hides the replies under it. The reply pages a UI walks keep removed and deleted replies as tombstones too, so a raw walk scores like the community (see [Re-sort a page locally](#4-re-sort-a-page-locally-optional)). That is the whole algorithm. pkc-js owns everything around it: pinned threads first (`pinnedFirst`), the optional age window (`maxAge`), chunking into pages, the moderation exclusions on the threads being ranked. The file contains no date arithmetic and never sees a pinned flag.

The same `score` function runs on a client that installed this package, so a UI can re-sort a page it holds and land on the community's order. See [For UI developers](#for-ui-developers).

### Cost on the community

The built-in `active` reads one number off each post's CommentUpdate (`lastReplyTimestamp`). This sort has to look at the replies, so each post-page generation reads each post's reply rows once more. pkc-js streams them one batch of posts at a time, so the cost is extra database reads per generation, not memory. Post pages are rebuilt on every publish and at least every 15 minutes. On a small or medium board this is not measurable; the pkc-js benchmark for the shape of this sort is `test/benchmarks/page-generation-bench.mjs` in the pkc-js repository.

## Requirements

- pkc-js `>=0.0.114` on the machine running the community (configurable page sorts, `settings.pages`, the page sort types exported from the root, and tombstone replies passed to `score`, pkc-js#407)
- pkc-js `>=0.0.143` to publish the sort under a key other than `active` (an entry's `sortName`)
- pkc-js `>=0.0.165` types to compile against this package: since then pkc-js requires a `log` (a `@pkcprotocol/pkc-logger` `Logger`) on the factory and on `validatePageSortSettings`, and so does this package. This is a type requirement: the sort does not use `log` yet, so a community on an older pkc-js still runs it
- bitsocial-cli `>=0.20.0` to install the package with `bitsocial page-sort install` (the release that ships pkc-js 0.0.165, where `log` became required)
- Node.js `>=22.19` on the machine running the community (what pkc-js requires since 0.0.132)
- ESM-only environment

## Install and configure on your community

`settings.pages` works like `settings.challenges`: a list of entries per scope, each naming a sort by registry `name` or by file `path`, with string options. `settings` is replaced wholesale on edit, so pass the existing settings along. Any change to `settings.pages` regenerates every CommentUpdate once on the next pass; that is the one-time cost of the edit.

### With pkc-js (TypeScript), running your own node

```bash
npm install @pkcprotocol/active-page-sort
```

Register the factory under a name when creating the PKC instance, then name it in the community's settings:

```ts
import PKC from "@pkcprotocol/pkc-js";
import activePageSort from "@pkcprotocol/active-page-sort";

const pkc = await PKC({
    // ...your options
    pageSorts: { "@pkcprotocol/active-page-sort": activePageSort }
});

const community = await pkc.createCommunity({ address: "yourboard.bso" });
await community.edit({
    settings: {
        ...community.settings,
        pages: {
            posts: [
                {
                    name: "@pkcprotocol/active-page-sort",
                    options: { noBumpKeywords: "sage", bumpLimit: "300" },
                    preloaded: true
                }
            ],
            replies: [{ name: "old", preloaded: true }, { name: "new" }]
        }
    }
});
```

This is the configuration 5chan boards run ([5chan#1254](https://github.com/bitsocialnet/5chan/issues/1254)), and the one every example below repeats. The preloaded `old` reply sort is what an imageboard shows inside a thread (oldest first). `new` is there because 5chan's board view previews a thread's newest replies and fetches them under that key. It is not preloaded, so none of its pages are embedded in the record and a client fetches them on demand; it is still listed in `community.pageSorts.replies` and still generated for every thread. Leave `replies` unset to keep pkc-js's five default reply sorts.

### By file path

A `path` entry loads a file from the filesystem of the process running the community (the RPC server, under RPC). Point it at this package's entry file:

```ts
await community.edit({
    settings: {
        ...community.settings,
        pages: {
            posts: [
                {
                    path: "/absolute/path/to/node_modules/@pkcprotocol/active-page-sort/dist/index.js",
                    options: { noBumpKeywords: "sage", bumpLimit: "300" },
                    preloaded: true
                }
            ],
            replies: [{ name: "old", preloaded: true }, { name: "new" }]
        }
    }
});
```

A `path` entry publishes no `name` in `community.pageSorts` (the client cannot know which package a path is). Prefer the registry `name` when you can.

Without a `name`, a UI can only recognise the sort by its options: an entry with no `name` that publishes `noBumpKeywords` or `bumpLimit` is taken to be this sort. So a `path` entry with both options unset, or both listed in `privateOptions`, is not recognised as this sort by any UI. The order still applies; the UI just has nothing to show for it.

### With bitsocial-cli

Install the package on the machine running the daemon, then name it in the community's settings (bitsocial-cli `>=0.20.0`). Put the settings in a file, here `pages.json`:

```json
{
    "settings": {
        "pages": {
            "posts": [
                {
                    "name": "@pkcprotocol/active-page-sort",
                    "options": { "noBumpKeywords": "sage", "bumpLimit": "300" },
                    "preloaded": true
                }
            ],
            "replies": [{ "name": "old", "preloaded": true }, { "name": "new" }]
        }
    }
}
```

```bash
bitsocial page-sort install @pkcprotocol/active-page-sort

bitsocial community edit yourboard.bso --jsonFile ./pages.json
```

`install` registers the factory under the package name and reloads a running daemon, so there is no restart; with no daemon running it applies at the next start. `community edit` merges the file into the community's current settings, so unlike `community.edit` in pkc-js there is nothing to pass along; the `posts` and `replies` lists are replaced whole.

Use the file rather than `--settings.pages...` flags for this configuration. Page sort options are strings, and the CLI turns a numeric flag value into a number, so `'--settings.pages.posts[0].options.bumpLimit' 300` is rejected along with the rest of the edit. In the file, `"300"` stays a string.

`bitsocial page-sort remove` refuses while a community's `settings.pages` still names the package, because a community naming a missing sort keeps publishing without it. `list`, `remove`, upgrades and troubleshooting are covered in bitsocial-cli's [page sort packages doc](https://github.com/bitsocialnet/bitsocial-cli/blob/master/docs/page-sorts.md).

### With pkc-js over RPC

Install the package on the RPC server (with `bitsocial page-sort install` when the server is a bitsocial-cli daemon, or through the `pageSorts` option of the PKC instance behind it). A client then names the sort like any other, and installs nothing itself:

```ts
import PKC from "@pkcprotocol/pkc-js";

const pkc = await PKC({ pkcRpcClientsOptions: ["ws://localhost:9138"] }); // no pageSorts option

const community = await pkc.createCommunity({ address: "yourboard.bso" });
await community.edit({
    settings: {
        ...community.settings,
        pages: {
            posts: [
                {
                    name: "@pkcprotocol/active-page-sort",
                    options: { noBumpKeywords: "sage", bumpLimit: "300" },
                    preloaded: true
                }
            ],
            replies: [{ name: "old", preloaded: true }, { name: "new" }]
        }
    }
});
```

The RPC client knows which names the server has registered, and rejects an edit naming any other with `ERR_RPC_CLIENT_PAGE_SORT_NAME_NOT_AVAILABLE_ON_SERVER` before the round trip. That error means the package is not installed on the server, or the daemon has not loaded it.

### Choosing the wire key

The sort publishes under `active` unless the entry sets its own `sortName` (pkc-js `>=0.0.143`). That also lets you list the sort more than once, each entry under its own key:

```ts
pages: {
    posts: [
        { name: "@pkcprotocol/active-page-sort", options: { noBumpKeywords: "sage", bumpLimit: "300" }, preloaded: true }, // key: active
        { name: "@pkcprotocol/active-page-sort", sortName: "activeNoLimit", options: { noBumpKeywords: "sage" } }           // key: activeNoLimit
    ]
}
```

Two entries resolving to the same key are rejected (`ERR_PAGE_SORT_DUPLICATE_SORT_NAME`). Renaming a key is a `settings.pages` edit like any other: the old key is gone from the record, with no alias. A UI that only reads `community.posts.pages.active` does not show a sort published under another key, so keep the default unless you know your users' UIs follow `community.pageSorts`. The key never changes the order: `score` does not read it.

### Options

Page sort options are strings, like challenge options. Unlike challenge options they are **public by default**: everything set in `options` is published in `community.pageSorts.posts[key].publicOptions` (`key` is `active` unless the entry sets its own `sortName`) unless its name is listed in the entry's `privateOptions`.

| Option | Required | Published in `publicOptions` | Default | Description |
|---|---|---|---|---|
| `noBumpKeywords` | no | yes, unless listed in `privateOptions` | unset (plain bump order) | Comma-separated keywords, e.g. `sage` or `sage,nobump`. A reply whose content has a whole line equal to one of these does not bump its thread. Exact and case-sensitive |
| `bumpLimit` | no | yes, unless listed in `privateOptions` | unset (no limit) | A positive integer, e.g. `"300"`. Only a thread's first this many counted replies, saged or not, can bump it; past the limit it sinks while staying open. Counted replies are the ones the `exclude*` options keep, the same set as the thread's `replyCount` |
| `maxAge` | no | always (reserved) | none | pkc-js reserved: a sliding window such as `"36h"`, `"7d"`, `"2w"`, `"1M"`, `"1y"`. Threads older than the window drop out of the pages (pinned threads bypass it) |
| `pinnedFirst` | no | always (reserved) | `"true"` | pkc-js reserved: pinned threads first and outside the window. `"false"` treats them as ordinary threads |
| `excludeRemovedComments`, `excludeDeletedComments`, `excludeCommentPendingApproval`, `excludeCommentWithApprovedFalse` | no | always (reserved) | `"true"` for the `posts` scope | pkc-js reserved moderation filters on the threads the sort ranks. `score` also applies them to the replies: a reply one of them drops does not bump, the replies under it still do. Replies that do not belong to the community never reach `score`: pkc-js drops them itself (the always-on community identity rule since pkc-js 0.0.120, which replaced the `excludeCommentsWithDifferentCommunityAddress` option, [pkc-js#401](https://github.com/pkcprotocol/pkc-js/issues/401)) |

Keep `noBumpKeywords` public unless you have a reason not to: a UI reads it to know the board supports sage, to put the keyword on the wire the way the sort reads it, and to mark saged replies. With the option private the order still applies but UIs cannot do any of that. The same goes for `bumpLimit`: a UI compares it to a thread's `replyCount` to show that the thread no longer bumps. The reserved options cannot be made private (`ERR_PAGE_SORT_RESERVED_OPTION_CANNOT_BE_PRIVATE`): a client re-sorting a page must know how its comment set was filtered. Their full semantics are in the pkc-js page sorts doc, "Reserved options". If pkc-js adds a reserved exclusion, this package needs a release that applies it to replies too.

### Validation

The entry is validated when the community is created, on every edit (rejecting the whole write) and on start. This package rejects:

- `noBumpKeywords` set but holding no keyword (`""`, `" , ,"`): that would silently be plain bump order. Unset it instead.
- More than 64 keywords, or a keyword over 128 characters.
- A keyword containing a line break, which can never equal a line.
- `bumpLimit` set to anything but a positive integer (`"0"`, `"-1"`, `"1.5"`, `"300 replies"`, `""`). Surrounding whitespace is trimmed. Unset it for no limit.

Failures surface as `ERR_PAGE_SORT_SETTINGS_VALIDATION_FAILED` inside pkc-js's aggregated `ERR_PAGE_SORT_SETTINGS_VALIDATION_FAILED_FOR_PAGE_SORTS`.

### What is published

```ts
community.pageSorts = {
    posts: {
        active: { // the wire key: the entry's `sortName` when it sets one
            name: "@pkcprotocol/active-page-sort", // absent for a path entry
            description: "Bump order where a reply whose content has a line equal to a configured keyword does not bump its thread, with an optional bump limit",
            publicOptions: {
                noBumpKeywords: "sage",
                bumpLimit: "300",
                pinnedFirst: "true",
                excludeRemovedComments: "true",
                excludeDeletedComments: "true",
                excludeCommentPendingApproval: "true",
                excludeCommentWithApprovedFalse: "true"
            }
        }
    }
};
```

Add `noBumpKeywords` to the entry's `privateOptions` to keep the list out of the record. UIs then cannot mark saged replies; the order still applies.

## For UI developers

Nothing here is required to display the board: the community publishes the pages already ordered. These are the extras a UI can offer.

### 1. Know the board supports sage

```ts
import { findPublishedActivePageSorts } from "@pkcprotocol/active-page-sort";

const [published] = findPublishedActivePageSorts(community.pageSorts?.posts); // undefined on a board without this sort
const keywords = published?.publicOptions.noBumpKeywords; // "sage"
const pages = published && community.posts.pages[published.sortName]; // the key is `active` unless the owner chose another
```

Do not read `community.pageSorts.posts.active` directly. The key is a label the owner chooses: this sort may be published under another key, and on a board that publishes `pageSorts` a key named `active` may be any sort. `findPublishedActivePageSorts` recognises the sort by what is published under the key: a `name` of `@pkcprotocol/active-page-sort`, or, for a sort the community loaded by file path (which publishes no `name`), a `noBumpKeywords` or `bumpLimit` among its `publicOptions`. It returns every match in the community's order, each with its `sortName` (the wire key), `name` and `publicOptions`: an owner can list the sort more than once with different options, and a reply is saged relative to one of them. A published sort need not have pages of its own: when a board's whole comment set fits its preloaded pages, pkc-js publishes only those (its single-chunk shortcut), and a UI derives the other sorts locally (step 4).

A board that never configured `settings.pages` has no `pageSorts`; its `active` is the built-in and `sage` is just text.

### 2. Put `sage` on the wire the way the sort reads it

The convention is a whole line of the reply's `content` equal to the keyword. When the user types `sage` in an Options field, append it to the content as its own line:

```ts
const content = userText.trimEnd() ? `${userText.trimEnd()}\nsage` : "sage";
```

The sort file is the contract. A board that wants another convention edits the keyword list, not the UI.

### 3. Mark saged replies

```ts
import { isNoBumpReplyForOptions } from "@pkcprotocol/active-page-sort";

const saged = isNoBumpReplyForOptions(reply.content, published?.publicOptions); // `published` from step 1
```

`isNoBumpContent(content, keywords)` and `splitKeywords(raw)` are the same test without the options lookup, and `bumpTimestamp({ postTimestamp, replies, keywords, options, bumpLimit })` gives a thread's effective bump time from a reply tree walked from reply pages, tombstones included, with the published `publicOptions` as `options` and `parseBumpLimit(publicOptions.bumpLimit)` as `bumpLimit`. `isCountedReply(reply, options)` is the exclusion check on its own. `src/no-bump.ts`, which also holds `findPublishedActivePageSorts`, imports nothing and bundles for a browser.

### 4. Re-sort a page locally (optional)

pkc-js exports no sorter: the package's `score` is the whole contract. A UI that wants to re-order threads between community publishes (a user's own reply just landed, say) applies `score` itself. This sort declares `requireReplies`, so it needs each thread's replies: walk a flat reply sort (`newFlat` / `oldFlat`) when the post carries one, otherwise the nested sort's pages recursively, at every depth. Walk all of it: every page of every chain, for every thread you re-sort. `score` receives a plain list and cannot tell a partial walk from a complete one, so a thread whose newest bump is on a page you did not fetch ranks too low, with no error. Hand each post its descendants by `parentCid`, as walked, tombstones included, and pass the published `publicOptions` as `options`. `score` skips what the published `exclude*` options drop, keeping the replies under it, so no filtering is needed on the UI side. Pass the options as published: without the `exclude*` flags nothing is skipped. Reply pages keep removed and deleted replies only while the reply sort's `excludeRemovedComments` and `excludeDeletedComments` are `"false"` (the default). A reply sort with either turned on leaves tombstones out, and a nested one loses the replies under them too, so check `community.pageSorts.replies` and walk a published reply sort that keeps them. If none does, a client cannot reproduce the community's order. The worked example of the walk and the re-sort is `test/node-and-browser/pages/page-sorts-client-test-util.ts` in pkc-js; this package's own copy of the re-sort is `test/unit/resort-like-a-ui.ts`. A re-sorted page is still one slice of one sort: re-sorting it gives that slice in another order, not the whole board.

```ts
import { createLogger } from "@pkcprotocol/pkc-logger";
import activePageSort, { PACKAGE_NAME, findPublishedActivePageSorts } from "@pkcprotocol/active-page-sort";

const log = createLogger({ namespace: "my-ui:active-page-sort" }); // or a child of the logger your app already has

const [published] = findPublishedActivePageSorts(community.pageSorts?.posts);
if (!published) throw Error("this board does not publish the sort");
// The sort's own page: preloaded, or fetched from pageCids[published.sortName]. When it has neither, the board's
// preloaded page holds the whole comment set (pkc-js's single-chunk shortcut) and is the input to re-sort.
const cid = community.posts.pageCids[published.sortName];
const page = community.posts.pages[published.sortName] ?? (cid ? await community.posts.getPage({ cid }) : Object.values(community.posts.pages)[0]);
if (!page) throw Error("the board has no page to re-sort yet");
const file = activePageSort({ pageSortSettings: { name: PACKAGE_NAME, options: published.publicOptions }, log });
const scored = page.comments.map((pageComment, index) => {
    const { replies, ...commentUpdate } = pageComment.raw.commentUpdate; // score never sees the preloaded reply slice
    return { pageComment, index, score: file.score({ comment: pageComment.raw.comment, commentUpdate, options: published.publicOptions, baseTimestamp: Math.round(Date.now() / 1000), replies: descendantsOf(pageComment.cid) }) };
});
scored.sort((a, b) => b.score! - a.score! || a.index - b.index); // then hoist pinned unless publicOptions.pinnedFirst === "false"
```

The factory takes a required `log`, as pkc-js types it since 0.0.165. On a community pkc-js passes its own. A UI calling the factory itself brings one: install `@pkcprotocol/pkc-logger` and call `createLogger`, or pass the logger the app already has. pkc-js exports the `Logger` type but nothing that builds one.

Treat `community.pageSorts[].name` as data: look it up in your own registry, never import from it.

## Exports

| Export | What it is |
|---|---|
| `default` / `activePageSort` | The `PageSortFileFactory` pkc-js calls, with `{ pageSortSettings, log }` |
| `SORT_NAME`, `DESCRIPTION`, `optionInputs`, `validatePageSortSettings` | The file's declared surface, for config UIs and tests. `validatePageSortSettings` takes `{ pageSortSettings, log }` (`ValidatePageSortSettingsArgs`). `SORT_NAME` (`active`) is the default wire key, not necessarily the one a board publishes under |
| `PACKAGE_NAME`, `findPublishedActivePageSorts` | `"@pkcprotocol/active-page-sort"`, and the lookup of this sort in `community.pageSorts.posts` whatever key it is published under. Import-free |
| `NO_BUMP_KEYWORDS_OPTION`, `BUMP_LIMIT_OPTION` | `"noBumpKeywords"` and `"bumpLimit"`, the option keys. Renaming one is a new contract |
| `splitKeywords`, `isNoBumpContent`, `parseBumpLimit`, `bumpTimestamp`, `isNoBumpReplyForOptions` | The matching rules, import-free, for browsers |
| `isCountedReply`, `EXCLUSION_OPTIONS` | Whether a reply can bump at all: the published `exclude*` options checked against its own CommentUpdate, never its ancestors. Import-free |
| `PageSortFile`, `PageSortFileInput`, `PageSortFileFactory`, `PageSortFileFactoryInput`, `PageSortFileFactoryArgs`, `PageSortScoreArgs`, `PageSortReplyEntry`, `PageSortScope`, `CommunityPageSortSetting` | Re-exported pkc-js types (root exports since pkc-js 0.0.110) |
| `PageSortSettingsEntry` | Alias of `CommunityPageSortSetting`, the `settings.pages` entry the factory receives |

## Development

Use Node 22.23.5+ on 22.x, 24.22.3+ on 24.x, or 26.15.1+ on 26.x to run the SDK tests. The published sort does not require the test SDK.

```bash
npm install
npm run typecheck
npm test            # unit tests: no network, no daemon
npm run test:e2e    # builds, starts a throwaway kubo daemon, runs a real community with this sort
```

| Path | What it is |
|---|---|
| `src/active-page-sort.ts` | The factory: `sortName`, `scope`, `requireReplies`, `optionInputs`, `score`, `validatePageSortSettings` |
| `src/no-bump.ts` | Keyword splitting, the line match, the tombstone rule, the bump-time fold. Imports nothing |
| `src/types.ts` | Re-exports of the pkc-js page sort types |
| `test/unit/` | The contract: match semantics, scorer, validation, and a client re-sort reproducing the community order |
| `test/e2e/` | A kubo daemon from the `kubo` npm package on ports 15301/18380/24301 (override with `KUBO_E2E_*_PORT`), a pkc-js community configured by `path`, `sage` and normal replies at depths 1 to 3, author deletions, including a deleted sage reply whose answer still bumps, read back by a second PKC over IPNS and re-sorted from the walked reply tree |

The e2e writes everything under `.tmp/` in the repository and removes it afterwards.

## License

GPL-3.0-or-later, the same as pkc-js.
