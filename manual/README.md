# Docs AI-readiness checker: user manual

The Docs AI-readiness checker is an n8n workflow. It reads every page of a documentation site, scores each page on structure that AI agents depend on, and writes a report with an overall score, a per-page table and the top fixes.

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Install and run n8n](#install-and-run-n8n)
- [Import the workflow](#import-the-workflow)
- [Configure the workflow](#configure-the-workflow)
- [Run the check and read the report](#run-the-check-and-read-the-report)
- [How the scores are calculated](#how-the-scores-are-calculated)
- [Extend the workflow](#extend-the-workflow)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)

## Overview

AI agents and retrieval-augmented generation (RAG) systems don't read documentation the way people do. They split pages into chunks, embed the chunks, and retrieve a few of them to answer a question. A page is easy for an agent to use when:

- Its headings form a clean outline, so each chunk keeps its context.
- Its title and meta description say what the page is for, so the right page is retrieved.
- Its paragraphs are short, so one chunk holds one idea.
- Its code blocks name their language, so an agent knows what it is running.
- Its links work and its content is current, so answers don't point to dead or outdated pages.

The workflow checks each of these on every page, and checks whether the site publishes `/llms.txt`, a short index that points AI agents to the important pages. An optional step asks an LLM whether an agent could answer a how-to question from each page alone.

The canvas is split into five sections, each with a sticky note:

1. **Triggers and settings**: run by hand or weekly, and edit every setting in one node.
2. **Discover pages**: read `sitemap.xml`, or crawl the home page when there is no sitemap.
3. **Check each page**: fetch, score and link-check every page.
4. **Optional LLM review**: rate each page with an LLM (off by default).
5. **Report and outputs**: build and save `report.md` and `report.csv`, and optionally email the report.

![The full workflow canvas with its five sections](../screenshots/01-workflow-canvas.png)

## Prerequisites

- Docker (Docker Engine on Linux, or Docker Desktop on macOS and Windows)
- A modern web browser
- A documentation site that you're allowed to crawl
- Optional: an Anthropic, OpenAI or Ollama account for the LLM review
- Optional: an SMTP account for the email report

The workflow was tested on n8n 3.6.8.

## Install and run n8n

1. Create a folder for the reports:

   ```bash
   mkdir -p ~/n8n-output
   ```

2. Start n8n:

   ```bash
   docker run -it --rm --name n8n -p 5678:5678 \
     -e GENERIC_TIMEZONE=UTC \
     -v n8n_data:/home/node/.n8n \
     -v ~/n8n-output:/home/node/.n8n-files \
     docker.n8n.io/n8nio/n8n
   ```

   The `n8n_data` volume keeps your workflows and credentials between restarts. The second volume maps `/home/node/.n8n-files`, the folder that n8n is allowed to write to, onto `~/n8n-output` on your computer. Set `GENERIC_TIMEZONE` to your own time zone, for example `Asia/Bangkok`, if you want the weekly schedule to follow your local time.

3. Open <http://localhost:5678> in your browser.
4. Fill in the **Set up owner account** form.
5. Select **Next**.

## Import the workflow

1. Download [`workflow/docs-ai-readiness-checker.json`](../workflow/docs-ai-readiness-checker.json).
2. In n8n, create a new workflow.
3. Select **⋯** (More actions) next to the workflow name.
4. Select **Import JSON**.
5. Choose `docs-ai-readiness-checker.json`.
6. In the **Importing this from an AI tool?** dialog, select **Skip**.

The canvas shows 31 nodes, and n8n saves the workflow as **Docs AI-readiness checker**.

The exported file contains no credentials. The two LLM nodes and the email node are deactivated, so the workflow runs and publishes without any accounts.

## Configure the workflow

### Set the target site and thresholds

1. Double-click the **Settings** node.
2. Change the values you need:

   | Setting | Default | What it does |
   |---|---|---|
   | `siteUrl` | `https://docs.dnsmaster.lol` | The site to check. The workflow reads `<siteUrl>/sitemap.xml` and `<siteUrl>/llms.txt`. |
   | `maxPages` | `200` | The most pages to check in one run. |
   | `excludePathPrefixes` | `/tags/` | Comma-separated path prefixes to skip, such as tag or category listing pages. |
   | `titleMinChars` | `10` | The shortest page title that passes. |
   | `titleMaxChars` | `70` | The longest page title that passes. |
   | `maxParagraphWords` | `120` | The longest paragraph, in words, that passes. |
   | `staleAfterMonths` | `12` | Pages whose `Last-Modified` date is older than this are flagged as stale. |
   | `llmMaxChars` | `40000` | The most characters of page text sent to the LLM. |
   | `enableLlmReview` | `false` | Turns the LLM review on or off. |
   | `outputDir` | `/home/node/.n8n-files` | The folder inside the container that the reports are written to. |

3. Close the node.

![The Triggers and settings section](../screenshots/02-section-triggers-settings.png)

### Set up the optional LLM review

The review asks an LLM one question about each page: *Can an agent answer a how-to question from this page alone?* The LLM replies with a score from 1 to 5 and one reason.

1. Double-click the **Anthropic chat model** node.
2. Under **Credential**, select **Connect to Anthropic**.
3. In **API Key**, paste your Anthropic API key.
4. Select **Save**.
5. Close the node.
6. Select the **Anthropic chat model** node.
7. Press **D** to activate it.
8. Select the **Rate page with LLM** node.
9. Press **D** to activate it.
10. Double-click the **Settings** node.
11. Set `enableLlmReview` to `true`.
12. Close the node.

To use OpenAI or a local Ollama model instead, delete the **Anthropic chat model** node and connect an **OpenAI Chat Model** or **Ollama Chat Model** node to the **Model** input of **Rate page with LLM**. When Ollama runs on the same computer as Docker, set **Base URL** in the Ollama credential to `http://host.docker.internal:11434`. On Linux, also add `--add-host=host.docker.internal:host-gateway` to the `docker run` command.

The review sends each page to the model once per run, with up to `llmMaxChars` characters of page text. When a page is longer, the prompt tells the model that the text is truncated.

![The Optional LLM review section with the two LLM nodes deactivated](../screenshots/05-section-optional-llm-review.png)

### Change the schedule

1. Double-click the **Run weekly (Monday 06:00)** node.
2. Set the interval, day and time you want.
3. Close the node.
4. Rename the node so its name matches the new schedule.
5. Select **Publish**.
6. Enter a version name.
7. Select **Publish**.

The schedule only runs while the workflow is published. The time follows the `GENERIC_TIMEZONE` you set when you started n8n.

### Set up the optional email report

1. Double-click the **Email report (optional)** node.
2. Create an SMTP credential.
3. Enter the sender address in **From Email**.
4. Enter the recipient address in **To Email**.
5. Close the node.
6. Select the node.
7. Press **D** to activate it.

The email body is the Markdown report, and the subject shows the overall score.

## Run the check and read the report

1. Select **Execute** at the bottom of the canvas.

   Every node that runs turns green and shows how many items passed through it. On the sample site, a run takes about 30 seconds.

   ![A successful run with the green run path](../screenshots/07-successful-execution.png)

   ![The Check each page section after a run, with item counts on each connection](../screenshots/08-successful-execution-detail.png)

2. Open `~/n8n-output/report.md` on your computer.

   The report starts with a summary: the site, the run time, the number of pages checked, the overall score, whether `/llms.txt` exists and whether the LLM review was on. Next come the top fixes, ranked by how many points each would win back, with up to three example pages each. The report ends with the pass rate for every check, a table of every page and an explanation of the score.

   ![The rendered report.md](../screenshots/10-report-rendered.png)

3. Open `~/n8n-output/report.csv` in a spreadsheet to sort and filter the results.

   The CSV file has one row per page, with the score, a pass or fail for each check, the raw counts and every issue found.

4. To inspect a single page, double-click the **Score page** node.
5. In the **Output** panel, select **Table**.
6. Select the search icon.
7. Type a word from the page path or from one of its issues.

   ![The Score page output in table view, filtered to one page](../screenshots/09-code-node-output-table.png)

Sample reports from a real run against `https://docs.dnsmaster.lol` are in [`sample-output/`](../sample-output/), with and without the LLM review.

## How the scores are calculated

Each page starts at 0 and earns the weight of every check it passes, up to 100. The overall score is the average page score. A page that doesn't load scores 0.

| Check | Passes when | Weight |
|---|---|---:|
| One H1 | The main content has exactly one H1. | 15 |
| Heading order | No heading skips a level, for example H2 then H4. | 10 |
| Meta description | The page has a non-empty `<meta name="description">`. | 15 |
| Title length | The `<title>` is between `titleMinChars` and `titleMaxChars` characters. | 10 |
| No empty sections | No heading is followed directly by another heading of the same or higher rank (for example, an H2 straight after an H2 or H1). | 10 |
| Short paragraphs | No paragraph has more than `maxParagraphWords` words. | 10 |
| Code language tags | Every `<pre>` block has a `language-*` class or a `data-lang` attribute. | 10 |
| Internal links | Every internal link answers a HEAD request with a 2xx or 3xx status. | 15 |
| Freshness | The `Last-Modified` header is no older than `staleAfterMonths`. Pages without the header pass. | 5 |

The heading, paragraph and code checks look only at the main content: the workflow uses `<main>` (or `<article>`, or `<body>`) and removes `<nav>` and `<aside>` elements first, so menus and tables of contents don't count. The link check covers every internal link on the page, including navigation, and sends one HEAD request per unique link.

`/llms.txt` isn't part of the page score. When it's missing, the report lists it as the first fix, because it affects the whole site.

The LLM score (1 to 5) appears in its own column and doesn't change the page score.

![The Check each page section](../screenshots/04-section-check-each-page.png)

## Extend the workflow

### Add a check

1. Double-click the **Score page** node.
2. Add your test, for example:

   ```javascript
   checks.hasSummary = /<p\b[^>]*class=["']?summary/i.test(content);
   if (!checks.hasSummary) flag('hasSummary', 'No summary paragraph');
   ```

3. Close the node.
4. Double-click the **Apply link results** node.
5. Add the check and its weight to `WEIGHTS`.
6. Close the node.
7. Double-click the **Build report** node.
8. Add the same weight to `WEIGHTS`, a name to `LABELS`, a short column name to `SHORT` and a fix to `FIX`.
9. Add a row for the check to the **How the score works** table at the end of the code.
10. Close the node.

Keep the weights adding up to 100 so that scores stay comparable between runs.

### Send the results to Google Sheets or Notion

1. Drag from the output handle on the right of **Apply link results** to an empty part of the canvas.
2. Search for **Google Sheets** or **Notion**.
3. For Google Sheets, select the **Append or Update Row** action. For Notion, select the **Database Page** resource and the **Create** operation.
4. Connect your Google or Notion credential.
5. Map `path`, `score` and `issues` to your sheet columns or database properties.

**Apply link results** outputs one item per page, so the node writes one row or one database page per page. To store only the summary, connect the node to **Build report** instead and map `overallScore` and `topFixes`.

![The Report and outputs section](../screenshots/06-section-report-outputs.png)

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| **Save report.md** fails with a message that access to the file isn't allowed. | n8n only writes inside `/home/node/.n8n-files`. Keep `outputDir` inside that folder. |
| **Save report.md** fails with a permission error. | On Linux, the container runs as user ID 1000. Run `sudo chown 1000:1000 ~/n8n-output` and run the workflow again. |
| The report lists tag, category or archive pages. | Add their path prefixes to `excludePathPrefixes`, for example `/tags/,/categories/`. |
| Every page scores 0 with `Page returned HTTP 403`. | The site blocks automated requests. Ask the site owner to allow your IP address, or add a `User-Agent` header in **Fetch page**. |
| Many links are reported as broken with status 405. | The server rejects HEAD requests. Change **Check links (HEAD)** to use GET. |
| The run takes a long time. | Lower `maxPages`, or raise the batch size in **Fetch page** and **Check links (HEAD)**. |
| The report says the LLM review is on, but no page was rated. | Activate **Rate page with LLM** and **Anthropic chat model**, and check that the chat model has a valid credential. |
| **Publish** is greyed out with "1 node has issues". | An active node is missing its credential. Add the credential, or deactivate the node. |
| The weekly run starts at the wrong time. | Set `GENERIC_TIMEZONE` in the `docker run` command, and restart n8n. |

Before you change n8n settings or upgrade n8n, use **⋯ > Export JSON** to keep a backup of the workflow, and back up the `n8n_data` volume.

## Limitations

- The workflow parses HTML with regular expressions. It doesn't run JavaScript, so pages that build their content in the browser look empty.
- Nested sitemap index files and compressed `sitemap.xml.gz` files aren't followed. When the sitemap is an index, point `siteUrl` at a section that has its own sitemap, or extend **Read sitemap URLs**.
- The workflow doesn't read `robots.txt`. Run it only against sites you own or have permission to crawl.
- `Last-Modified` often shows when the site was last deployed, not when the page content last changed, so the freshness check can miss stale pages.
- Only internal links are checked. External links aren't requested.
- The checks measure structure, not accuracy. A page can score 100 and still be wrong.
- LLM scores vary between models and runs, and each review costs API tokens.
