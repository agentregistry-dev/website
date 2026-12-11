# Chatbot module

The agentregistry docs assistant — the "Ask AI" widget on `/docs/` pages.

Ported from the Solo Enterprise for agentgateway docs assistant
(`solo-io/docs`, `assets/js/chatbot/`). The logic is the same; see
[Differences from solo-io/docs](#differences-from-solo-iodocs).

## Architecture

```
assets/js/chatbot/
├── index.js      # Entry point — reads the page index, renders <App/>
├── app.js        # The Preact component: state, persistence, all markup
├── stream.js     # ChatStreamer — SSE streaming from the assistant endpoint
├── ui.js         # ThinkingAnimator + MarkdownRenderer (buffered streaming render)
└── markdown.js   # marked + highlight.js + DOMPurify configuration
```

| Module | Responsibility |
| --- | --- |
| `index.js` | Reads `#chatbot-page-index` and the mount node's `data-favicon`, then renders `<App/>` into `#chatbot-widget`. Holds `AGENT_ENDPOINT` and `PRODUCTS`. |
| `app.js` | One Preact class component. Conversation state, `sessionStorage` persistence, page context, `@` mention autocomplete, feedback, export, and every piece of markup. |
| `stream.js` | An `EventSource`-shaped handle over `fetch()` + `ReadableStream`, so HTTP status codes (429 in particular) are visible before the stream opens. No UI concerns. |
| `ui.js` | `ThinkingAnimator` (the bouncing dots) and `MarkdownRenderer`, which buffers tokens and reveals an unfinished code block line by line. |
| `markdown.js` | Configures marked for GFM, highlights code with highlight.js, and sanitizes the result with DOMPurify before it reaches `dangerouslySetInnerHTML`. |

## Dependencies

All of them are vendored in [`assets/js/vendor/`](../vendor/README.md) and
bundled into one file, so the widget contacts no third-party origin at runtime:
preact + htm, marked, DOMPurify, and highlight.js (core plus the YAML grammar).

The two highlight.js theme stylesheets stay separate, at `assets/css/vendor/`,
because the enabled one has to follow the reader's theme. Both are wired up in
[`layouts/_partials/chatbot.html`](../../../layouts/_partials/chatbot.html).

## Highlighting: YAML only

Only YAML is highlighted; every other code block is plain escaped text. The
reason is measured: highlight.js colors keywords, strings, variables and
comments, so a command line such as `arctl apply -f agent.yaml` yields zero
token spans no matter which grammar runs. This corpus is ~228 `sh` fences, ~55
`console` and ~10 `yaml`, and Hugo's own Chroma output for those `sh` blocks is
equally plain — so plain shell in an answer matches the page around it.

An untagged fence is treated as YAML when its first non-empty line is `---` or
has a `key:` shape. `highlightAuto()` must never be called: with one grammar
registered it would force YAML onto shell text. To add a language, vendor its
grammar and register it — see the header of `markdown.js`.

## Build

Hugo Pipes (esbuild) bundles the modules from the partial:

```go-html-template
{{- $opts := dict "targetPath" "js/chatbot.bundle.js" "minify" hugo.IsProduction "target" "es2015" "format" "iife" -}}
{{- $js := resources.Get "js/chatbot/index.js" | js.Build $opts | fingerprint -}}
```

htm parses its templates with its own parser — no `new Function`, no runtime
eval — so the bundle runs under a `script-src` that forbids `'unsafe-eval'`.

## Backend

Queries go to `GET {AGENT_ENDPOINT}/query?q=…&product=…&sessionId=…&pages=…` and
stream back as SSE `token`, `done`, and `error` events. Feedback goes to
`POST /feedback` and `POST /feedback/comment`.

`product` selects the documentation corpus. This site sends `agentregistry` (the
open source corpus); the enterprise corpus is `solo-enterprise-for-agentregistry`.
An id must match the backend's own list, which
`GET https://assistant.docs.solo.io/products` returns — an unknown id does **not**
error: the backend falls back to its default product and answers from the wrong
corpus. The `PRODUCTS` comment in `index.js` carries the full checklist for
adding the second corpus; the in-widget selector appears on its own once there
are two.

## Differences from solo-io/docs

- **Eligible URLs.** `DOCS_PATH_RE` in `app.js` matches `/docs/…`. The
  agentgateway docs are versioned by path segment (`/latest/…`, `/2.3.x/…`), so
  there that regex matched a version. `getVersionPrefix()` returns a constant
  `/docs/` here for the same reason.
- **Tailwind.** solo-io/docs ships a generated utility sheet (`chatbot.tw.css`)
  because its theme's Tailwind bundle is precompiled. This site compiles
  Tailwind itself, and Tailwind v4's automatic source detection scans this
  directory, so all 225 utility classes the widget renders at runtime already
  land in `main.css` — no generated sheet and no `@source` line needed. They
  never appear in Hugo's emitted HTML or in `hugo_stats.json`, so if a future
  Tailwind or Hugo change narrows that detection, the widget loses its layout
  wholesale; `@source "../js/chatbot"` in `assets/css/main.css` is the fix, but
  note that Hugo's `css.TailwindCSS` did not honour that path when tried.
- **Where it renders.** The docs partial gates on the agentgateway product; this
  one gates on `.Section == "docs"`.

## Customization

Endpoint and corpus: the `AGENT_ENDPOINT` and `PRODUCTS` constants in `index.js`.

Animation timing and keyframes live in `assets/css/chatbot.css`:
`dialogSlideIn`, `spin` (avatar), `bounceSingle` (thinking dots), `blink` (code
cursor), and `codeLine` (code line reveal).

## Browser proof (Cloudflare Turnstile)

`browser-proof.js` proves to the assistant backend that a real browser on this
site sends the requests. It is off until the site config has a Turnstile site
key; with no key the widget loads nothing from Cloudflare and behaves as before.

How it works:

1. When the visitor opens the chat, the widget calls `prepareBrowserProof()`.
   The module loads
   `https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit`
   and runs one challenge (`turnstile.render` with `appearance:
   'interaction-only'`, so nothing shows unless Cloudflare asks the visitor to
   interact). Nothing is loaded from Cloudflare before the chat opens.
2. It sends the token to `POST <endpoint>/browser-pass` and stores the pass
   from the answer (`{ pass, expiresIn, maxRequests }`) in `sessionStorage`,
   with a count of the requests that used it.
3. `proofFetch` — used for `GET /query`, `POST /feedback` and
   `POST /feedback/comment` — sends the pass in the `X-Docs-Assistant-Pass`
   header. A question that finds no pass waits for the challenge in progress,
   and the chat shows "Checking your browser…" next to the thinking dots. It
   waits at most 20 seconds until the backend has once answered
   `browser_proof_required`, and from then on until the challenge ends.
4. While the chat is open, the module makes the next pass in the background 5
   minutes before the current one expires, or when it has 3 requests left. A
   question therefore does not go out with a pass that the backend refuses.
   A short pass is renewed in the last quarter of its life: the backend gives
   a pass of 5 minutes while it cannot reach Cloudflare, and that pass must
   not start its own renewal at once.
5. On a 403 with `"code": "browser_proof_required"` it takes a new pass and
   repeats the request once.
6. On a 404 with `"code": "browser_proof_disabled"` from `POST /browser-pass`,
   the backend has the proof switched off. The module shows no failure, starts
   no more checks in that page, and sends requests without a pass, until the
   backend answers `browser_proof_required`.

If Cloudflare asks the visitor to click a checkbox, the chat dialog shows a
dark overlay with a card, "One quick check", that holds the checkbox. The
question waits until the check ends. Turnstile renders into the element with
`data-proof-slot` in that card, and the widget shows the overlay only between
the `docs-assistant-proof` events `interactive` and `done` on `window`. Most
visitors never see it: for them the check is invisible, and it ends while they
type the first question.

While the overlay shows, it is above every other part of the dialog, the
feedback modal included. The rest of the dialog is `inert`, so the keyboard
cannot reach the controls under the overlay, and the focus moves to the card.
When the check ends, the focus goes back to the question box. If the visitor
closes the chat during the check, `browser-proof.js` renders a new checkbox
when the chat opens again.

A check can fail: the Turnstile script cannot load, Cloudflare does not accept
the browser or the network (even after a click), the visitor does not click in
time, or the backend refuses the token. Then:

- The chat shows a notice above the message box at once. It says what to do
  (let the network reach `challenges.cloudflare.com`: a firewall, VPN, proxy or
  content blocker can block it) and has a "Try again" button
  (`retryBrowserProof()`).
- A question that waited for the check goes out without a pass. A backend that
  does not enforce the proof answers as before. One that does answers 403, and
  the chat shows a message that points to the button.
- After 2 failed checks in a row in one page, only the button, or a reload,
  starts the next check. Without this stop, a visitor whose browser Cloudflare
  does not accept gets a new checkbox with every question, and each one fails.
- The backend hears nothing of a failed check: a route for that would be open
  to anyone. A solved check says how it went in the body of
  `POST /browser-pass` (`interactive`, `attempt`), next to its token, and the
  backend counts it (`doc_workflow_browser_check_solved_total`,
  solo-io/agent-framework). For the visitors who never pass, read Cloudflare's
  Turnstile analytics.

The site key is public. The matching secret key lives only in the backend
(`TURNSTILE_SECRET_KEY` of doc-workflow, solo-io/agent-framework).

For a local test without a Cloudflare account, use Cloudflare's test site keys:
`1x00000000000000000000BB` (always passes, invisible),
`2x00000000000000000000BB` (always fails, invisible),
`3x00000000000000000000FF` (forces an interactive challenge). They produce the
token `XXXX.DUMMY.TOKEN.XXXX`, which only a backend started with the test
secret `1x0000000000000000000000000000000AA` accepts.
On a local host (`localhost`, `127.0.0.1`, `*.localhost`) the widget uses only
these test site keys and switches the proof off for any other key: the
production widget does not list local hosts, so its challenge fails there.

A Content-Security-Policy on the site must allow
`https://challenges.cloudflare.com` in `script-src` and `frame-src`.

`browser-proof.js` is the same file in solo-io/docs, agentgateway/website and
agentregistry-dev/website. No tool keeps the copies in step: change all three together.
