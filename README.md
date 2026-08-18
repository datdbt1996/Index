# SP RQ Engine — Audit Dashboard (web app)

`index.html` is the whole application. One file, ~226 KB, no build step, no server-side code.

## Zero network dependencies

Chart.js v4.5.0 is inlined rather than loaded from a CDN. The inlined copy was taken from
npm `chart.js@4.5.0` and its SHA-384 was verified byte-identical to the pinned CDN build.

Verified in the shipped file:

| Check | Result |
| --- | --- |
| External `src` / `href` / `action` attributes | 0 |
| `fetch` / `XMLHttpRequest` / dynamic `import()` calls | 0 |
| Absolute URLs outside Chart.js licence comments | 1 (the Outlook draft deep link) |

It renders fully offline. The only outbound link is the *Open draft in Outlook* button,
which the reader clicks deliberately.

## Hosting

**Any static web server.** Drop `index.html` in the document root. Apache, nginx, IIS, S3,
Azure Static Web Apps, an internal file share over HTTP — all work with no configuration.

**SharePoint / Teams Files — expect this to fail by default.** SharePoint Online serves
`.html` from a document library with a download header rather than rendering it. That is a
deliberate security choice, not a misconfiguration. Making it render needs a tenant admin to
run `Set-SPOSite -Identity <site> -DenyAddAndCustomizePages 0`, after which appending `?web=1`
to the file URL usually opens it in the browser. Without SharePoint admin, this route is closed.

**Email attachment.** Works with no setup, but every recipient keeps a frozen private copy and
there is no single source of truth.

## Before you publish

The page contains real operational data: guest names, booking codes, partner email addresses,
Outlook message IDs and verbatim excerpts of partner mail. Host it somewhere internal.
Do not put it on a public static host.

`<meta name="robots" content="noindex,nofollow">` and `referrer: no-referrer` are set, but those
are hints to well-behaved crawlers, not access control. Use real authentication if the host
offers it.

## Refreshing the data

The page renders a snapshot. It does not poll the mailbox — it cannot, because Hare M365 is a
command-line agent rather than a web service, and a browser page has no route to it.

History lives in `../ledger/sp-rq-history.json`, which is append-only. Each engine cycle is added
with `../ledger/append_cycle.py`; messages are keyed by Outlook message ID so overlapping scan
windows do not double-count. To publish a newer view, re-run the engine, append the cycle, then
regenerate and replace `index.html`.

## Known gaps carried into this build

- **DMARC / DKIM / SPF are not evaluated on any message.** Hare exposes no
  `Authentication-Results` header, so Gate 0 rests on address matching alone.
- **Drafts reply to the internal relay.** Reply-all on a Trip.com special request resolves to
  `vnoperation@ohmyhotel.com`, not the partner. The execution rules call for a dedicated partner
  address, and that address list has not been loaded.

Both are stated on the dashboard itself, not only here.
