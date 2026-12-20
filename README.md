# n8n Docs AI-readiness checker

An n8n workflow that checks whether a documentation site is ready for AI agents and retrieval-augmented generation (RAG). It reads every page of the site, scores each page on the structure that agents depend on, and writes a report with an overall score, a per-page table and the top fixes.

![The workflow canvas](screenshots/01-workflow-canvas.png)

## What it checks

| Check | Why it matters to an agent |
|---|---|
| Exactly one H1, and no skipped heading levels | Chunkers split on headings. A clean outline keeps each chunk in context. |
| A meta description, and a title of a sensible length | Retrieval uses them to pick the right page. |
| No empty sections, and paragraphs under 120 words | One idea per chunk gives cleaner retrieval. |
| A language tag on every code block | The agent knows what each snippet is and how to run it. |
| Internal links that resolve (HEAD request) | Answers don't send readers to dead pages. |
| Freshness from `Last-Modified` (stale after 12 months) | Outdated pages give outdated answers. |
| `/llms.txt` present | The site tells agents where its key pages are. |
| Optional LLM review | An LLM rates each page from 1 to 5: *Can an agent answer a how-to question from this page alone?* |

Each threshold is a setting in one **Settings** node. The LLM review and the email report are off by default, and the workflow runs with no credentials at all.

## Results on a real site

A run against <https://docs.dnsmaster.lol> (37 pages after excluding tag listings) scored **96/100**. The top fixes it found:

1. Publish `/llms.txt`.
2. Fix skipped heading levels on 7 section index pages (H1 straight to H3).
3. Shorten 4 page titles that run past 70 characters.
4. Split one 133-word paragraph.
5. Tag one untagged code block on the home page.

With the LLM review on, full articles mostly scored 5 and index pages scored 1, because index pages only link to the answers. The full reports are in [`sample-output/`](sample-output/).

![The rendered report](screenshots/10-report-rendered.png)

## Repository contents

| Path | Contents |
|---|---|
| [`workflow/docs-ai-readiness-checker.json`](workflow/docs-ai-readiness-checker.json) | The workflow, ready to import. No credentials inside. |
| [`manual/README.md`](manual/README.md) | User manual: install, import, configure, run, read the report, extend, troubleshoot. |
| [`screenshots/`](screenshots/) | Canvas, section, run and output screenshots (1440 × 900 at 2×). |
| [`sample-output/`](sample-output/) | `report.md` and `report.csv` from a real run, with and without the LLM review. |

## Quick start

1. Start n8n:

   ```bash
   mkdir -p ~/n8n-output
   docker run -it --rm --name n8n -p 5678:5678 \
     -e GENERIC_TIMEZONE=UTC \
     -v n8n_data:/home/node/.n8n \
     -v ~/n8n-output:/home/node/.n8n-files \
     docker.n8n.io/n8nio/n8n
   ```

2. Open <http://localhost:5678> and create the owner account.
3. Create a workflow, then select **⋯ > Import JSON** and choose `workflow/docs-ai-readiness-checker.json`.
4. Open the **Settings** node and set `siteUrl` to your documentation site.
5. Select **Execute**.
6. Open `~/n8n-output/report.md`.

The [manual](manual/README.md) covers each step in detail, plus the LLM review, the schedule and the email report.

## Tested with

- n8n 3.6.8 (Docker image `docker.n8n.io/n8nio/n8n`)
- Claude Sonnet 5.5 for the optional LLM review

## License

[MIT](LICENSE)
