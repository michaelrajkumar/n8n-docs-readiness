# Docs AI-readiness report

- **Site:** https://docs.dnsmaster.lol
- **Run:** 2026-12-20 15:10 UTC
- **Pages checked:** 37 (found through sitemap.xml; 104 excluded by excludePathPrefixes)
- **Overall score:** **96/100**
- **llms.txt:** missing (HTTP 404)
- **LLM review:** on (37 of 37 pages rated)

## Top fixes

1. **Publish /llms.txt: a short index that points AI agents to your key pages.** Site-wide.
    - `/llms.txt` returned HTTP 404
2. **Do not skip heading levels (H2 then H3, never H2 then H4), so chunkers keep sections together.** 7 page(s) affected.
    - `/api/`: Skipped heading level: H1 to H3 at "Quickstart: ship your first parcel"
    - `/dita/`: Skipped heading level: H1 to H3 at "DITA sample: microcontroller watchdog timer"
    - `/docs-engineering/`: Skipped heading level: H1 to H3 at "Making documentation answerable by AI agents"
3. **Write page titles that are specific and short enough to show in full.** 4 page(s) affected.
    - `/infrastructure/cloud-init-first-boot/`: Title is 72 characters (aim for 10-70)
    - `/security/spamhaus-drop-nftables/`: Title is 79 characters (aim for 10-70)
    - `/user-guides/android-mdm-enrollment/`: Title is 79 characters (aim for 10-70)
4. **Split long paragraphs: one idea per paragraph makes cleaner retrieval chunks.** 1 page(s) affected.
    - `/infrastructure/dns-over-tls/`: 1 paragraph(s) over 120 words (longest 133)
5. **Tag every code block with its language, so agents know what to run.** 1 page(s) affected.
    - `/`: 1 of 1 code block(s) have no language tag

## Pass rate by check

| Check | Weight | Pages passing |
|---|---:|---:|
| One H1 | 15 | 37/37 |
| Heading order | 10 | 30/37 |
| Meta description | 15 | 37/37 |
| Title length | 10 | 33/37 |
| No empty sections | 10 | 37/37 |
| Short paragraphs | 10 | 36/37 |
| Code language tags | 10 | 36/37 |
| Internal links | 15 | 37/37 |
| Freshness | 5 | 37/37 |

## Results by page

| Page | Score | H1 | Order | Meta | Title | Sections | Paras | Code | Links | Fresh | LLM |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `/` | 90 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | 1 |
| `/api/` | 90 | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 1 |
| `/dita/` | 90 | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 1 |
| `/docs-engineering/` | 90 | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 1 |
| `/infrastructure/` | 90 | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 1 |
| `/infrastructure/cloud-init-first-boot/` | 90 | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/infrastructure/dns-over-tls/` | 90 | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | 5 |
| `/security/` | 90 | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 1 |
| `/security/spamhaus-drop-nftables/` | 90 | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/troubleshooting/` | 90 | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 1 |
| `/user-guides/` | 90 | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 1 |
| `/user-guides/android-mdm-enrollment/` | 90 | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/user-guides/family-device-policy-planning/` | 90 | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | 2 |
| `/about/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 1 |
| `/api/authentication/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/api/errors/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/api/idempotency/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/api/pagination-and-rate-limits/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/api/payments-card-payment/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/api/quickstart/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/api/release-notes/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 4 |
| `/api/shipments-reference/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/api/webhooks/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/dita/watchdog-timer-dita-sample/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/docs-engineering/docs-as-code-workflow/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/docs-engineering/docs-for-ai-agents/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 3 |
| `/docs-engineering/error-message-guidelines/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/docs-engineering/information-architecture-diataxis/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/docs-engineering/release-notes-that-get-read/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/infrastructure/caddy-static-site-deploys/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/infrastructure/systemd-timers/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/security/ssh-hardening/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/security/wazuh-ssh-bruteforce-lab/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/troubleshooting/slow-page-loads-dns-or-tunnel/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/troubleshooting/vpn-mtu-blackholes/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/user-guides/postage-meter-quick-start/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| `/user-guides/postage-meter-troubleshooting/` | 100 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |

## How the score works

Each page starts at 0 and earns the weight of every check it passes (maximum 100). The overall score is the average page score. A page that does not load scores 0.

| Check | Passes when | Weight |
|---|---|---:|
| One H1 | The main content has exactly one H1 | 15 |
| Heading order | No heading skips a level (H2 to H4) | 10 |
| Meta description | The page has a non-empty meta description | 15 |
| Title length | The title is 10-70 characters | 10 |
| No empty sections | No heading is followed straight away by a heading of the same or higher level | 10 |
| Short paragraphs | No paragraph is over 120 words | 10 |
| Code language tags | Every code block has a language tag | 10 |
| Internal links | Every internal link answers a HEAD request with 2xx or 3xx | 15 |
| Freshness | Last-Modified is 12 months old or newer (pages without the header pass) | 5 |
