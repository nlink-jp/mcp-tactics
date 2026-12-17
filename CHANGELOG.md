# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.19.0] - 2026-12-18

### Changed

- `bucket-mcp`: many objects, such as a period of logs, are one call of its new
  `download_objects`, with the period as a range of keys, instead of one
  `download_object` per file. The index, the decision table and
  `references/object-storage.md` say so.

## [0.18.0] - 2026-12-16

### Added

- **`bucket-mcp`, the 29th server** — read-only S3 and GCS. Whose bucket it is
  decides the tier: your own is tier 1; a bucket under investigation is tier 4,
  because requests are signed and the owner's access log can name your account.
  A new row in the decision table routes such a bucket to the URL row instead.
- `references/object-storage.md`: the ownership question, ordering, versions,
  and what to do when a sign-in is missing.

## [0.17.1] - 2026-11-29

### Fixed

- `log-search`: bigquery-mcp's errors carry `retryable` only when it is true
  (since bigquery-mcp moved onto nlink-jp/mcptool); an error without it is
  not worth retrying as it stands. The reference said every error carried it.
- `web-search`: Brave `research` is no longer "ignored on cancel" — the server
  abandons the request, but a run Brave has received is billed all the same,
  so cancelling still saves nothing. Keep `max_seconds` small.

## [0.17.0] - 2026-11-07

### Added

- **`cert-lookup`, the 28th server** (tier 2; an organization key for
  SSLMate, and Validin's for history). It answers which certificates the
  public Certificate Transparency logs recorded for a domain — issuer,
  validity, revocation, the other names on each, the CAA values that would
  authorize the CA — and, on request, a sample of past issuances. Only the
  domain names leave the machine and nothing reaches the domain itself, but
  every query is sent under the organization's keys, so it joins the keyed
  side of tier 2's attribution axis; the ladder's endpoints are unchanged. It
  is for the organization's own work only (Validin's terms).
- In the domain row it is the keyed read after the anonymous ones: the first
  issuance dates when the domain went live, the names outside the domain are
  leads back into the row, and the CAA values are compared with
  `doh-lookup`'s records. Enumerating names stays `rdns-lookup`'s job first,
  and history is for when *when* matters, at one of Validin's 10 daily
  queries per domain. The quota and untrusted-content cautions name it.
- `references/cert-intel.md`: attribution and terms, which sibling answers
  which question (a certificate's SHA-256 is compared in `shodan-lookup`'s
  host answer, not searched — Shodan's fingerprint filter is SHA-1), ordering,
  and how to read an empty answer, the history sample, a missing latest date,
  an unknown revocation, an issuance before registration and a CAA mismatch.
  `references/network-intel.md`'s domain ordering points to it.

### Changed

- The attribution corollary's sentence about Shodan's crawlers names
  `shodan-lookup` instead of "it", which the new clause had moved four
  clauses away.

## [0.16.0] - 2026-11-07

### Added

- **`vpn-lookup`, the 27th server** (tier 2; organization keys for ipapi.is
  and/or proxycheck.io). It answers whether an IP is an intermediary — Tor, a
  commercial VPN, a managed privacy relay, a corporate or mail security
  gateway, a public DNS resolver, a satellite ISP, a proxy, hosting — and
  whose, as one verdict with `seen_by` naming the source that said so. No
  packet reaches the address, but every query is sent under the
  organization's keys, so it joins the keyed side of tier 2's attribution
  axis; the ladder's endpoints are unchanged. It is for the organization's
  own work only (ipapi.is's terms).
- In the IP row it is the first keyed read: it finishes the egress question
  that `tor-exit-lookup` and `icloud-relay-lookup` start offline, and
  `abuse-lookup`'s score is read only after it. `references/network-intel.md`
  gains a section on using it with the offline lists and on reading its
  verdicts (`none` is not a household line, `unknown` is a failed source,
  `seen_by` on one side is a coverage difference, `gateway` hides real users
  of a real company, `satellite` is no intermediary).

### Changed

- Wording the new server made false: `abuse-lookup` is no longer "the only
  metered step" of the IP ladder, nor one of "the only servers that need a
  credential to query". The IP chains in the URL and pcap playbooks now
  include `vpn-lookup` before `abuse-lookup`.

## [0.15.0] - 2026-11-07

### Changed

- **`malware-lookup` follows its v0.4.0 sources: CIRCL hashlookup and Hybrid
  Analysis.** Team Cymru MHR and MalwareBazaar were dropped there because their
  free tiers are limited to non-commercial use. `references/hash-intel.md` is
  rewritten for the new evidence: only Hybrid Analysis `malicious` is malware,
  `whitelisted` is a second known-good source, and anything weaker reads
  `unknown` with the upstream verdict shown; `unknown` is often just "never
  uploaded"; without the free key there is no malicious signal at all and
  EICAR reads `known_good`; file names and the family hint are third-party
  text; nothing is ever submitted.
- **Tier 2's attribution axis now includes `malware-lookup`.** Its Hybrid
  Analysis side is keyed, so every hash looked up lands in the operator's
  account history. For a unique sample from a targeted intrusion, ask
  `otx-lookup` with `anonymous: true` first, or use it keyless. The ladder's
  endpoints are unchanged.
- The server index row, the file-hash decision row and `gti-intel.md` (which
  still said "three free sources") are updated to match.

## [0.14.0] - 2026-11-07

### Added

- **`opencti-lookup`, the 26th server** (tier 2; a key issued by the
  provider of an OpenCTI instance). It reads one instance read-only — IOCs
  through observables and indicators with sightings and decay, threat actors,
  malware and ATT&CK techniques by name, alias or technique id, their
  relationships, reports and attachments — and contacts nothing but that
  instance. Every query is recorded against the issued key and visible to the
  provider, with no anonymous mode, so it sits with `gti-lookup` at the far end
  of tier 2's attribution axis; the endpoints of the ladder are unchanged
  (#3). It comes after the anonymous reads and beside `otx-lookup` as
  campaign context in the IP, domain, hash and URL rows (the URL row also
  takes a suspicious mail's sender), adds who exploits a CVE to the CVE row,
  and a new decision row covers **a threat actor, malware family or ATT&CK
  technique by name**. New playbook: `references/opencti-intel.md`, which
  also says that an item's TLP marking decides where a writeup may carry it.

### Changed

- Three servers, not two, are described as existing only where a key is
  configured; `otx-lookup` is no longer described as the only server that
  answers whether an indicator belongs to a known operation, nor
  `gti-lookup` as the only one with related IOCs for a CVE.
- The name-search route no longer offers `gti-lookup`: the Standard licence
  this fleet runs cannot search actors by name, and its names arrive through
  `lookup_ioc` associations.
- The description gains OpenCTI, actors, ATT&CK techniques, IOC照会 and
  攻撃グループ (1,023 characters).

## [0.13.0] - 2026-11-04

### Removed

- **The production servers — `voice-studio`, `video-studio` and
  `image-forge`** (organization ADR-027). The skill now covers a server only
  when choosing it, or the order of its calls, changes who can observe an
  investigation or where its material goes; these three only produce an
  artifact on the machine and have no place on that axis. Their index rows,
  the decision rows for voicing a script, combining slides with narration and
  generating an image, the narrated-deliverable chain, and their triggers in
  the description are gone. `report-studio-mcp` is not added for the same
  reason (#1, #2). 28 → 25 servers.

### Changed

- `references/media.md` is now **`references/transcription.md`** and covers
  only `voice-scribe` and `gem-scribe`, whose choice decides whether a
  recording leaves the machine.
- SKILL.md, both READMEs and AGENTS.md state the inclusion criterion, so the
  count is not read as every MCP server nlink-jp ships.

## [0.12.0] - 2026-10-09

### Added

- **`shodan-lookup`, the 28th server** (tier 2; Shodan key, Membership or
  above). It answers what an IP exposes to the Internet — open ports,
  products, TLS certificates, inferred CVEs and when each was seen — without
  sending anything to the target, but every address and search word is
  recorded against the operator's Shodan account. It joins `abuse-lookup` at
  the end of the IP row, and a new decision row covers **pivoting from one
  host to others** (`count_services`, which is free, before
  `search_services`, which spends a query credit and is refused below the
  operator's floor). New playbook: `references/exposure-intel.md`.

### Changed

- `gti-lookup` is no longer described as the only server that needs a paid
  key, and `otx-lookup` no longer as the only one that widens an
  investigation.
- The description gains Shodan and 公開ポート and drops the hash algorithm
  names, to stay under the 1,024-character limit (1,020).

## [0.11.1] - 2026-09-22

### Changed

- `references/browser.md`: `upload_file` now takes the same required
  `work_dir` as the file-producing tools and hands the page only a file under
  it, and a screencast `filePath` must lie under `work_dir` (chrome-pilot-mcp
  0.8.0). The reference says to copy the file into `work_dir` first and what a
  `path_not_allowed` refusal means.

## [0.11.0] - 2026-09-20

### Added

- **`cve-lookup`, the 27th server** (tier 2; no key, no account). The "CVE you
  need context on" row used to end in "without `gti-lookup` this row has no
  in-fleet answer — research it on the web"; it now starts with `get_cve`
  (CVSS, CISA KEV, EPSS, SSVC, exploit and patch signals) and keeps `gti-lookup`
  for what only it has. Two new rows: **a product** (`match_product`, not
  `search_cves` — and read `vendor_unverified`, because the index does not
  filter by vendor) and **a vendor advisory** (`get_advisory` /
  `search_advisories`, where `has_cve: false` lists what vendors disclosed
  before a CVE ID existed).
- `references/vuln-intel.md`: which tool for which question, the five shapes
  that mean "the index has no data" and the one that means "not an answer", and
  the per-IP quota shared by every process on the machine.
- The anonymous-reads corollary names `cve-lookup` and what its queries can
  still reveal (a product name, search words); the standing cautions cover its
  quota and that CVE descriptions and advisory prose are third-party text.
- `tests/check-fleet.sh`, run by `make check`: the server index in `SKILL.md`
  is the single source of the fleet, and every statement of the server count
  and the references table is held to it.

### Fixed

- `README.ja.md` still said 24 servers, two behind.
- The references table did not list `bigquery-mcp` (covered by
  `log-search.md`) or `gem-scribe` (covered by `media.md`).

## [0.10.1] - 2026-09-14

### Changed

- `media.md`: the scribes no longer switch delivery mode. The result carries the
  transcript up to `max_bytes` (default 65536, `0` = no cap) and counts what the
  cap left out; the file holds all of it either way. "A short transcript comes
  back inline, a long one as a path with an excerpt" described a mechanism
  withdrawn in voice-scribe ADR-0011 / gem-scribe ADR-0003.

## [0.10.0] - 2026-09-13

### Changed

- **`work_dir` replaces `workspace_root` / `workspaceRoot` / `workspace_dir`
  across the fleet, and it is required.** SKILL.md now states the rule once —
  pass the absolute path of a directory you can read back — with the value to
  use under each runtime (Claude Code's scratchpad, Codex's cwd, the session
  work directory under gem-agent / lagent, which attach it themselves), and the
  reminder that one media chain shares one `work_dir`.
- **`splunk-mcp` and `pcap-analyzer` no longer write result files.** Rows come
  back in the response under an explicit cap (`max_rows`, `limit`, a byte
  budget) with what the cap dropped counted beside an exact total. log-search.md
  and pcap.md now say to page or raise the cap rather than wait for a path, and
  data-analysis.md no longer tells you to hand a Splunk JSONL file to
  `load_data`.
- `data-toolbox` workspaces live under the caller's `work_dir`, so the
  `host_work_dir` in a result is a path the caller can open; `load_data` reads
  any readable file except credential locations rather than an operator
  allowlist.
- `slack-mcp-extender`: `work_dir` **is** the containment boundary — an upload
  comes from inside it, a download lands inside it — replacing the operator's
  `allowed_roots`.
- `chrome-pilot`: `take_screenshot` / `screencast_start` take the same required
  `work_dir`; there is no server workspace to fall back to.

## [0.9.0] - 2026-09-12

### Added

- `web-fetch` — the fleet's 26th server: one URL's text, fetched from this
  machine. Tier 4 beside `chrome-pilot` (a visit from your IP, without a
  browser), so the tier-4 row and the doctrine now cover both, with a new
  corollary that `address_not_allowed` is the server's own guard working. New
  decision-table row "a URL you already have and need to read" (page with
  `offset`, `doc_id` for a changed page, prefer it to `llm_context` for a
  specific URL), the browser row and `references/browser.md` point readers of
  published content at it, `references/web-search.md` records that
  `llm_context` substitutes silently for URLs outside Brave's index, and
  `references/web-fetch.md` holds the tool order and pitfalls. The trigger
  (`description`) gains reading a web page by URL / ページ取得 with every
  earlier trigger kept, and stays under 1,024 characters by tightening its
  prose.

## [0.8.0] - 2026-09-12

### Added

- `brave-search` — the fleet's 25th server and its first web-search one.
  Tier 2 (a keyed third-party index read) for `web_search` / `llm_context`;
  the two Answers tools are flagged as possibly fetching pages, so a URL
  under investigation never goes to them. New decision-table row "a
  question about the world", a standing caution on metering and the Brave
  ToS, and `references/web-search.md` with the tool order and pitfalls
  (citations unreliable for non-English replies; `research` cannot be
  cancelled). The trigger (`description`) gains web search / Web検索 with
  every earlier trigger kept, and stays under 1,024 characters by tightening
  its prose.

## [0.7.2] - 2026-09-06

### Fixed

- `description` trimmed to 1,017 characters: claude.ai and the desktop app
  refuse a SKILL.md whose description exceeds 1,024 characters, and v0.7.1
  had grown to 1,085. Every trigger is kept, including the generic
  BigQuery one; only wording was tightened. The vendored validator does
  not check this limit yet.

## [0.7.1] - 2026-09-06

### Fixed

- The skill's trigger (`description`) now names BigQuery: querying,
  exploring or analysing your own data warehouse — any dataset, not only
  audit exports — plus the Japanese terms BigQuery・データウェアハウス・DWH・
  テーブル探索・SQL集計. v0.7.0 added the `bigquery-mcp` routes to the body
  but not to the line clients use to decide whether to load the skill, so
  a plain question about a BigQuery table never reached them.

## [0.7.0] - 2026-09-06

### Added

- **`bigquery-mcp`** — what your own BigQuery data warehouse holds
  (tier 1: only your own project sees the job). Listed in the tier-1 row,
  the investigation-layer index, and a new decision-table row for
  "a question about your own data warehouse"; the IP row's "your own
  telemetry first" now names it beside `splunk-mcp`. The server dry-runs
  every query and refuses non-SELECT, out-of-allowlist and over-budget
  queries — the row tells the agent to read the verdict rather than
  suspect its own call or runtime.

### Changed

- Ordering endpoints re-derived: `bigquery-mcp` has no target-contact
  capability, so the four-tier doctrine and its endpoints are unchanged.
- Fleet count in README and AGENTS.md re-counted from the server index.

## [0.6.0] - 2026-09-01

### Added

- **`gti-lookup`** — Google Threat Intelligence context (tier 2): an
  indicator's associated collections, sandbox behaviour served index-first,
  GTI-syntax IOC corpus search, the vulnerability catalogue with ATT&CK
  trees, and read-only LiveHunt ruleset inspection. New reference
  `references/gti-intel.md`; a new decision row for CVEs; the file-hash row
  gains the association/behaviour follow-up.
- **A conditional-presence rule, stated wherever the server is named**:
  `gti-lookup` requires a commercial GTI licence, so unlicensed environments
  simply do not have it configured — its absence is expected, and every
  route that names it applies only when it is present.

### Changed

- The tier-2 attribution corollary gains its far end: `gti-lookup` queries
  are always recorded against a commercial licence, with no anonymous mode —
  exhaust the anonymous reads first when attribution matters.
- Fleet count corrected to 23 servers (the v0.5.0 gem-scribe addition never
  bumped the stated 21).

## [0.5.2] - 2026-08-31

### Changed

- Finished the sync the v0.5.1 follow-up started, after an audit of every
  reference against the servers as released today:
  - **network-intel**: `get_reports` no longer writes large pages to a
    workspace file — the tactic is now `per_page`-sized inline pages walked
    with `page`, fetched once because every page is metered.
  - **url-triage**: `get_screenshot` returns the PNG as inline image content
    when it fits, so the tactic is to look at the image, not reason about a
    path.
  - **media**: the file-mediation claim now carries its real exception (short
    transcripts come back inline — the intro used to contradict the
    voice-scribe section) and the read-back rule: pass a `workspace_root` you
    can open, or every result is a path to nothing.
- Confirmed unchanged on the same audit: splunk-mcp's `workspace_root`
  (log-search), rdns's `truncated`/`matching_records` reading, and the
  hash-intel / campaign-context updates from v0.5.1.

## [0.5.1] - 2026-08-31

### Changed

- Followed the lookup servers off file mediation. `get_sample_info` returns the
  MalwareBazaar record inline in `record` and no longer takes a
  `workspace_root`; `get_pulse` pages a feed dump's indicators with `limit` +
  `page` instead of spilling them to a file.

## [0.5.0] - 2026-08-30

### Added

- **`gem-scribe`** — cloud transcription on Vertex AI's dedicated model, the
  counterpart of `voice-scribe`. Same tool shapes and the same output
  envelope, so switching between them costs nothing; up to 8 speakers against
  voice-scribe's 4, at the price of metering and of the audio leaving the
  machine.
- A fifth corollary to the doctrine. Re-deriving the ranking's endpoints for
  the new server did not move them — it cannot contact a party under
  investigation — but it surfaced an axis the ladder does not measure: **the
  ladder ranks who sees that you asked, not who sees what you have.** A
  recording under investigation handed to a cloud transcription service has
  left your control regardless of tier, so that case is decided before the
  cost trade-off is considered.

### Changed

- The "recording to transcribe" row now presents two servers with no default,
  and states the one case that is not a trade-off: investigation material
  stays local.
- `gem-scribe` also translates and names speakers (`translate_to`,
  `speaker_hints`); `voice-scribe` has no equivalent, so that is a second
  reason to reach for the cloud one on a meeting.
- `gem-transcribe` is archived. It was the envelope `voice-scribe` was
  described as compatible with, so those references now name `gem-scribe`.

## [0.4.0] - 2026-08-28

Catches the skill up with the fleet as of late August: the twenty-first
server, a proxy succession, and a stale skill pointer.

### Added

- **`voice-scribe`** — local transcription (whisper.cpp): a recording in, a
  transcript out, with optional speaker labels, and no audio leaving the
  machine. It had actually shipped two days before v0.3.0 counted "the
  twentieth server", so the count was already one short when it was written.
  The ranking's endpoints were re-derived and did not move — the server cannot
  contact a party under investigation, so it joins the production layer, not
  the tier ladder. It ships `get_usage`, so the three-server exception list is
  unchanged. New decision-table row for recordings, and a playbook section in
  `references/media.md`.

### Changed

- **`mcp-guardian` → `mcp-bridge` in the proxy table.** The governance proxy
  was archived on 2026-08-23, its governance layer never having entered
  service; the bridge role it actually performed continues as `mcp-bridge`
  (stdio ⇄ Streamable HTTP for servers demanding a pre-registered OAuth
  client). The standing instruction "a masked tool is masked deliberately"
  is retired with it: the bridge masks nothing, so a missing tool now means
  the upstream does not offer it, and an authentication failure is the
  operator's to fix rather than a call to retry.

### Fixed

- The voicing row pointed to the `radio-drama` skill, which was merged into
  `multi-actor-narration` and deleted upstream — the pointer now names only
  the surviving skill.

## [0.3.0] - 2026-08-10

Catches the skill up with the fleet's twentieth server, `otx-lookup`.

### Added

- **`otx-lookup`** — campaign context for an indicator, from OTX community
  pulses. Tier 2: it reads a third-party index and touches no target. Added to
  the tier table, the server index, the IP / domain / file-hash rows of the
  decision table, and a new row for the pivot from an indicator to the rest of
  a campaign.
- **[references/campaign-context.md](mcp-tactics/references/campaign-context.md)** —
  the per-domain playbook. Its core is how to read the result honestly:
  `incomplete` before trusting an empty answer, `pulses_held` vs `pulses_shown`
  because held is a lower bound, and `indicators_exact` which means "upstream
  stated a total", not "this list may be short".

### Changed

- **A fourth corollary to the doctrine: attributability inside tier 2.** The
  new server did not move the ranking's endpoints — they are still tier 1 and
  tier 4 — but it made an axis explicit that was always latent. `whois-lookup`,
  `doh-lookup` and `rdns-lookup` are anonymous reads; `abuse-lookup`,
  `urlscan-lookup` and `otx-lookup` carry a key, so the query lands in an
  account history someone else holds. `otx-lookup` is the only server where
  that choice is available per call, which is what makes the distinction worth
  writing down rather than leaving implied.

## [0.2.0] - 2026-08-08

Catches the skill up with the MCP fleet, which grew from 17 servers to 19.
Design: [ADR-018](https://github.com/nlink-jp/.github/blob/main/adr/018-mcp-observability-tiers.md),
amending ADR-003.

### Added

- **`chrome-pilot` and a fourth escalation tier.** `chrome-pilot-mcp` drives
  the Chrome on this machine, so a page it loads is a visit the site's
  operator can attribute to **us** — strictly more exposing than
  `urlscan-lookup scan_url`, which was the doctrine's ceiling. Tier 3 is now
  "target contact, by proxy" and tier 4 is "target contact, from you". The
  server is in the tactics book because the risk follows the capability, not
  because investigation is its purpose; the suspicious-URL chain explicitly
  has no `chrome-pilot` step. New playbook: `references/browser.md`.
- **`splunk-mcp`.** Searching our own Splunk is observed by nobody outside our
  infrastructure, which makes "have we seen this ourselves?" a tier 1 step —
  it now sits at the front of the unknown-IP ordering rather than being
  reached for last. Large results arrive as JSONL for `data-toolbox` to
  analyse. New playbook: `references/log-search.md`.
- `image-forge`'s `upscale` tool in the server index, and the `list_models`
  report of recorded-but-absent weights in `references/media.md`.

### Changed

- **Tier 1 is now "no external observer"**, widened from "answered from a
  local cache" so it admits `pcap-analyzer` (local container, no network) and
  `splunk-mcp` without weakening the promise. `pcap-analyzer`'s tier was
  previously blank.

### Fixed

- **"Every server ships `get_usage`" was false**, and it is a load-bearing
  instruction: `ask-gemini` and `ask-llm` expose one prompt-forwarding tool
  each, and `chrome-pilot` mirrors upstream `chrome-devtools-mcp`'s schemas.
  Stated as universal, it sent an agent looking for a tool that is not there.
  The instruction is now conditional and names all three exceptions.

## [0.1.0] - 2026-07-31

### Added

- Initial release as a standalone repository, split out of
  [skills-series](https://github.com/nlink-jp/skills-series) per
  [ADR-004](https://github.com/nlink-jp/.github/blob/main/adr/004-skills-series-umbrella.md).
  The skill itself is unchanged from skills-series v0.3.1 (17 MCP servers,
  2 proxies, 7 reference playbooks); earlier history lives in that repository.
- `make package` — builds `dist/mcp-tactics-vX.Y.Z.zip` with the skill folder
  at the zip root, ready to attach to a GitHub Release, unzip into
  `~/.claude/skills/`, or upload to claude.ai (Settings → Skills).
