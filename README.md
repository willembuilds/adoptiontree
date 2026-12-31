# Adoption Tree Model website

A landing page based on Willem Knaap's whitepaper, version 1.2 of December 2026 (build 2026-12-06; first
published September 2026 as version 1.0).
The original ink, bone and orange design and the animated tree are retained.

## How it is built

- **Site:** plain static files in `docs/` (index.html, privacy.html, unsubscribe.html, paper/, css/, js/, assets/,
  favicon.svg, CNAME). Hosted on GitHub Pages from `docs/` on the main branch of a public repository at
  https://adoptiontree.ai; only that folder is served on adoptiontree.ai. The repository itself is public, so the function source and this file can be read on GitHub. Every push deploys.
  No build step, no dependencies.
- **Explainer video:** `docs/assets/video/` holds the 87 second explainer (1080p30 H.264 at about 730 kbps, AAC mono,
  about 9 MB, moov atom first so it streams), its poster and WebVTT captions (22 cues). Version 2 of 4 November 2026
  keeps the original narration voice: the four survey-figure sentences (37%, 6%, BCG's two figures) were cut from the
  opening at the pauses between sentences, the lead-in silence was shortened so the first word comes at 1.05 s (the first sentence is the 4 October recording, so "of organizations" is spoken again after the 5 October cut), and
  nothing else in the voice track changed. The pictures were re-rendered from the site's own design system (Archivo,
  IBM Plex Mono, the tree of section 02, the wave ruler of 03, the handover strip of 04), one scene per section, and
  scene 05 ends on the portfolio effect: wave 1, 2 and 3 as shortening bars (faster, more reliable, lower cost per
  wave, an expected result per whitepaper p. 12) under the line "Project by project, the organization transforms."
  Copy rule for the film: every sentence on screen is a sentence the voice says, shown when it is spoken; everything
  else is a label or a figure. It is self-hosted on purpose: no third-party player, so the privacy promise of no
  cookies and no tracking holds. `#explainer` in index.html shows one play target over the poster until first play,
  then hands over to the browser's own controls; without JavaScript the native controls are there from the start.
  To replace the film, overwrite the three files, keep the names and bump the `?v=` keys. To rebuild it, see
  `tools/explainer/README.md`: every frame is a deterministic function of time in `film.html`, rendered with headless
  Chrome and encoded with AVFoundation; no ffmpeg needed. The line under the frame links the source of the one figure
  spoken in the film; when the film's figures change, that line and the whitepaper change with it.
- **Whitepaper requests:** supabase/functions/whitepaper, a Supabase Edge Function with four routes. The form
  posts first name, work email and consent; the function validates (syntax, a disposable and relay provider deny
  list, a DNS check that the domain can receive mail, explicit consent), stores the lead, and emails a personal
  access link valid for 7 days. Opening that link redeems a 10-minute signed Storage URL and redirects to the PDF.
  Every email carries an unsubscribe link that opens a confirmation page (mail clients can also use one-click). `GET /policy` serves the deny list so the browser
  validates against the same file as the server. The PDF has no public URL. No email is sent for marketing by
  the site itself.
- **Database:** supabase/migrations. `whitepaper_leads` holds one row per work email (lowercase) with status
  (active, unsubscribed, suppressed), the consent text and version agreed to, first-touch attribution
  (utm fields, referrer, landing page), request and send counters, and access timestamps. `whitepaper_events`
  logs every request, email, access and unsubscribe with the attribution of that moment. `whitepaper_attempts`
  holds hashed client addresses for rate limiting, pruned after an hour. Row level security is on with no
  policies: only the service role used by the function can read or write. `whitepaper_leads_overview` is the
  view to read in the dashboard.

## Run locally

    python3 -m http.server 4173 --bind 127.0.0.1 --directory docs

Open http://127.0.0.1:4173. The form posts to the live Supabase function, which accepts this local origin.

## Supabase setup (done once)

1. Project `khvblzrzvqdkjxckedbm` in region eu-central-1 (Frankfurt), so request records stay in the EU.
2. Apply the migrations in `supabase/migrations/` in order. The funnel migration also creates the signing key for
   access links inside Vault (`whitepaper_access_secret`) and the `whitepaper_secret()` function the Edge
   Function reads it with (service role only). Rotate the key with
   `select vault.update_secret(id, encode(gen_random_bytes(32), 'hex')) from vault.secrets where name = 'whitepaper_access_secret';`
   which invalidates every outstanding access link within a minute (the function caches the key for 60
   seconds). Unsubscribe links are signed with `whitepaper_unsub_secret`; do not rotate that one, or the
   unsubscribe links in every delivered email stop working.
3. Upload the PDF to bucket `whitepaper` as `The_Adoption_Tree_Model_Whitepaper_v1.2.pdf` (the object name is
   the `OBJECT` constant in the function; a new version means a new object, a new constant and a redeploy, and
   the previous object is renamed `ARCHIVED-<build date>-...`). With the CLI:
   `supabase storage cp <file> ss:///whitepaper/<name> --content-type application/pdf --experimental --project-ref <ref>`. The PDF itself is not part of this repository.
4. Deploy the function `whitepaper` (files: index.ts, policy.ts, email-policy.json) with JWT verification off:
   the browser form carries no token. Allowed site origins are listed in DEFAULT_ORIGINS; a comma-separated
   `ALLOWED_ORIGINS` secret overrides them without a redeploy.
5. Email delivery uses Resend. In the Supabase dashboard, Edge Functions, Secrets, add `RESEND_API_KEY`; in
   Resend, verify the sending domain adoptiontree.ai (it gives DNS records to add at the registrar). Optional
   secrets: `EMAIL_FROM` (default `The Adoption Tree® <willem@adoptiontree.ai>`), `EMAIL_REPLY_TO`, `SITE_URL`.
   Until the key is set, requests are stored but the form reports that the email could not be sent.

## Reading the requests

Supabase dashboard, Table editor, view `whitepaper_leads_overview`: first name, email, domain, status, consent
version and time, source and campaign, request and send counts, whether and when the paper was opened. Export CSV
from there. `whitepaper_events` answers which post or campaign produced a given request.

## Daily digest to the owner

Every morning at 06:00 UTC (08:00 Amsterdam in summer, 07:00 in winter) the database job `whitepaper_daily_digest`
(pg_cron) calls `POST /digest` on the function through pg_net, with a bearer token that lives in Vault as
`whitepaper_digest_secret`. The function emails `DIGEST_TO` (default willem@adoptiontree.ai, a function secret
overrides it) what moved in the last 24 hours (requests, downloads, unsubscribes, per person) followed by the full
requester list. Nothing moved, no email. To send one by hand, in the SQL editor:
`select public.whitepaper_digest_call(720, true);` (the last 30 days, sent even if nothing moved). The HTTP answer
lands in `net._http_response`. Same data, any time: the view `whitepaper_leads_overview` in the dashboard.

## Checks

    cd supabase/functions/whitepaper && deno test policy_test.ts && deno check index.ts && deno lint

Live checks with curl (the response never reveals whether an address is already stored):

    curl -s -X POST https://khvblzrzvqdkjxckedbm.supabase.co/functions/v1/whitepaper \
      -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Origin: https://adoptiontree.ai' \
      -d '{"first_name":"Jan","email":"jan@YOUR-OWN-DOMAIN","consent":true}'

A disposable or relay address returns 400 with "Please enter an email address we can send your access link to."; a valid request returns
`{"ok":true}` once the email provider is configured. Remove test rows from `whitepaper_leads` afterwards.

## Privacy

`privacy.html` describes in plain English what the form collects, why, who processes it (Supabase, Resend,
GitHub Pages), retention and how to unsubscribe. The typefaces are served from the site itself and nothing is stored in the visitor's browser. The consent text lives in the function
(CONSENT_TEXT, CONSENT_VERSION) and is stored with every lead. Both are written for review by privacy counsel
and make no compliance claims.

The form takes a first name, an email address and an optional organization. Consumer providers such as gmail
or icloud are accepted: the label still asks for a work address, it does not insist. Disposable and relay
domains stay blocked, and so does any domain that cannot receive mail. `email-policy.json` carries
`block_free: false`; flip it to `true` to close the gate again without touching any code. Requests that never
became a lead are counted in `whitepaper_rejections` by reason and domain only, never the address, and are
deleted after 90 days. Read them through `whitepaper_rejections_overview`.

Retention runs in the database on a schedule (`public.whitepaper_retention()`, pg_cron, hourly): hashed
client addresses older than an hour, active leads whose last request is older than 24 months (with their
events), and carried-over v1 rows that never consented after 90 days are deleted; unsubscribed and
suppressed leads older than 24 months keep only the address, status and dates, so the person is not
contacted again. The organization is inferred from the email domain alone (`inferred_company`); nothing is
looked up elsewhere. The stored name and consent evidence belong to the first submission; a repeat request
only counts.

Abuse limits: 30 requests per client address per 15 minutes, one email per address per minute, 5 emails per
address per day, 50 distinct addresses per email domain per day, 200 emails per day in total (`MAX_ATTEMPTS`,
`RESEND_COOLDOWN_MS`, `ADDRESS_DAILY_CAP`, `DOMAIN_DAILY_CAP`, `DAILY_SEND_CAP`). Every accepted request takes at
least `FLOOR_MS`, so response time does not reveal whether an address is stored. A provider failure is reported
to the visitor as 503 on purpose, and for five minutes after one, skipped sends report the same 503.

`accessed_at` and `download_count` record link opens. Corporate mail security (Safe Links, Proofpoint,
Mimecast) opens links on delivery, so treat them as "link opened", not as proof that a person read the paper.
The unsubscribe page also offers to block access emails altogether (status `suppressed`), for people whose
address was entered by someone else.

Note for the owner: access and unsubscribe links carry their token in the URL, so Supabase's request logs
(kept for a short period) contain live links. Limit dashboard access accordingly.

### Points for legal review

Not legal advice. The site is live; these items are still open for counsel to confirm.

- Legal basis and wording of the consent text for B2B marketing contact (consent is recorded at submission;
  the address is only proven when the emailed link is opened, see `accessed_at`).
- Resend receives first name and email address for every access email (the sending domain is in its eu-west-1 region; the company is US-based); Resend's data processing agreement is part of its terms, and the EU-US Data Privacy Framework is the transfer basis. Confirm, or move the sending domain to Resend's EU region.
- Retention periods (24 months for leads, 90 days for v1 rows and for refused requests, up to 2 hours for hashed addresses, 30 days after expiry for access codes).

## Content decisions

The landing page highlights the premise, six foundation blocks, six gates, transfer test, measurement,
the value ledger, assurance and five working tools, and answers the cost question from section 14
as one synthetic scenario, with blurred thumbnails of the five tool sheets that show their shape but not their content. The only survey percentages on the page are in the explainer film, each shown with its source and linked under the frame.
The 24-week reference is explicitly working time, with 9 to 12 months elapsed as a planning assumption in
regulated enterprises. The model is identified as a design proposal awaiting field evaluation.

The Node server that previously handled requests is kept on the branch `node-server-2026-09-14` of the
private repository willembuilds/the-adoption-house-website.

## Access links

The emailed link is `https://adoptiontree.ai/paper/?k=<12 character code>`. The code lives in
`whitepaper_access_codes` (7 days, revocable via `whitepaper_revoke_code`), not inside the link, so the URL
stays short and carries the site's own domain instead of a raw `*.supabase.co` address with a signed blob.
`docs/paper/index.html` exchanges the code for a 10 minute signed Storage URL through `/access?k=...&format=json`
and sends the reader straight to the PDF; it holds no secret and no file of its own. Links already sitting in
someone's inbox keep working: `/access?token=...` still accepts the legacy signed token.

## Registered-mark update, 31 October 2026

The live website and request-email templates use Adoption Tree® throughout. The
private download object is `The_Adoption_Tree_Model_Whitepaper_v1.1_Registered.pdf`
(43 pages; SHA-256 `4cd5599dfa8392f0af3fbcbbc0baa03680bb9b7c7ac958fb5c36528ba2981b88`).
The supplied PDF is unchanged; it contains 82 registered marks and no trademark marks
in extracted text. The preceding object remains private as a rollback copy. Existing
access codes keep using the current object after function deployment. Cover/preview
assets are rendered from the supplied PDF. Consent wording changes only the brand
symbol; new consent records use version `2026-10-31`, historical records are retained.
The explainer's closing title card and its poster use the registered mark. Since the
4 November 2026 re-cut, the narration is re-encoded (AAC mono) from the 31 October
track with the four figure sentences removed; the voice itself is unchanged.
Changed visual asset URLs carry `?v=20261031` so cached previews refresh.

## Version 1.2 update, 7 December 2026

The private download object is `The_Adoption_Tree_Model_Whitepaper_v1.2.pdf`
(50 pages, build 2026-12-06; SHA-256 `f6f6baeed955f533e52757d6a50afdc0084ab1e345e9c81120ca363444b79429`).
Version 1.2 adds section 14, Portfolio economics (pp. 36 to 39), and the assurance
pages "Assurance: who examines, and who decides" (pp. 28 and 29); the five tools moved
to pp. 41 to 45. The site copy that names the paper follows: version, date, page count,
the contents summary in the request section, the page references under each section and
the request email. The cover is page 1 of the supplied PDF and carries `?v=20261206`.
The version 1.1 registered object stays in the bucket as a rollback copy, renamed
`ARCHIVED-2026-10-31-...`. Existing access codes serve the new object after function
deployment. Consent wording did not change, so the consent version stays `2026-10-31`.

A second copy pass on 7 December 2026 added site copy on assurance (section 11, pp. 28 and 29)
and portfolio economics (section 14, pp. 36 to 39): three evidence cards in section 05 (the
value ledger, assurance by profile, three blocking conditions), a cost question and an audit question in the FAQ and
a reading route in the request section. The cost answer names no scenario figures beyond the
six-team setup and its timing. Older sentences follow the v1.2 wording: the steps of the wave
are called phases instead of blocks (the six foundation blocks keep their name) and M3 is
Build + release readiness. The stylesheet link in `docs/index.html` carries `?v=v12`.

A third pass on 7 December 2026 did two things. The explainer film was re-rendered so its end
card reads Version 1.2 (one line in `tools/explainer/build_film.py`); the narration track is the
same, sample for sample, and poster and captions did not change. Because the film lifts its
markup from the site, the wave ruler scene now shows M3 as Build + release readiness, as the
site does. The mp4 carries `?v=20261207`. And the site now carries a liability notice in the
footer (`.site-footer__notice`). On the home page and the paper page it is one sentence in
view and the full text under "Liability and use" (`#liability`; `main.js` opens it when a
link targets it). The text is the notice on p. 49 of the whitepaper, with "this paper"
widened to the site and the whitepaper, plus the counsel and trademark sentences of the
paper's terms of use and one sentence the paper does not need: the notice does not limit
rights under data-protection law and does not apply to the privacy policy. The privacy and
unsubscribe pages carry one line about the model and a link to the full notice, so the
exclusions do not sit under the opt-out and the privacy promises. When the paper's notice
changes, the footer changes with it. All four pages load `style.css?v=v12b` and the home
page loads `main.js?v=v12b`.

A second build of v1.2 replaced the first in the bucket on 7 December 2026 under the same object name. It is a US English copyedit with the same pagination and the same cover, so the function, the cover image and every page reference stand. The first build is kept as `ARCHIVED-2026-12-06-The_Adoption_Tree_Model_Whitepaper_v1.2.pdf`. Both builds carry build date 2026-12-06 in the colophon. The site copy follows the new wording: the comma in “as is,” in the liability notice, “a failure can bring it more work”, “priced”, “agreed on”, “scheduled date”, “Agree on what will go live”, “make” a decision instead of “take”, “right away” on the paper page and “check a consent box” on the privacy page.

## Consent wording, 31 December 2026

The consent text no longer covers "AI adoption services" or the application of the model within the
requester's organization. It covers updates about the whitepaper, the model and related research. The form,
the function (`CONSENT_TEXT`), the privacy policy and the unsubscribe page say the same. New consent records use
version `2026-12-31`; historical records keep the text and version they were given under.
