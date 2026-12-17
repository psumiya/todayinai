# Today in AI

A daily AI newsletter, published as a single static page at **[psumiya.github.io/todayinai](https://psumiya.github.io/todayinai/)**.

Each morning a scheduled job gathers the day's posts and videos from a pinned list of third-party sources, asks Claude to write the edition as structured data, checks that data against a strict set of rules, and renders it through a fixed template. The model writes JSON and never touches HTML, so the design cannot drift and there is no field where production chatter could land.

## How it works

```mermaid
flowchart LR
    S[data/sources.yaml] --> F[Fetch]
    F --> I[Today's items]
    I --> C[Claude<br/>schema-bound tool call]
    T[threads.json<br/>recent editions] --> C
    C --> V{Validate}
    V -- rejected --> C
    V -- accepted --> E[data/editions/<br/>YYYY-MM-DD.json]
    E --> B[Build<br/>Jinja templates]
    B --> P[GitHub Pages]
```

Fetching collects every allowed URL in the window and drops anything already recorded in the seen-URL ledger. Claude receives those items along with the storyline registry and the last few editions, and returns an edition through a `submit_edition` tool bound to `newsletter/schema.py`. Validation checks the schema, the thread names, where every link came from, and whether the reader-facing text leaks anything about how it was made. A rejected draft goes back to Claude with the exact problems listed, up to three attempts. The build step is deterministic: the same data always produces the same page.

## Rules the code enforces

- Every link in an edition must point to a URL fetched that day.
- An edition has exactly one lead story, three to five top stories, and only known thread names.
- Reader text is rejected if it narrates source gaps or production, such as "blogs were quiet" or "compiled at".
- A thread with no substantive update for 10 days goes inactive and leaves the prompt, while staying visible in the Storylines view.
- There is one edition per date, so rerunning the same day does nothing.

## Running it locally

`run_local.sh` does a full daily run. It creates `.venv`, installs requirements, installs the `ant` CLI if it is missing, signs you in with `ant auth login` when there is no working credential, and then runs `newsletter.run`. Any arguments are passed through to it.

```bash
./run_local.sh
```

The other entry points work inside the same environment:

```bash
python -m newsletter.build            # rebuild dist/ainews.html from data/
python -m newsletter.check_sources    # probe feeds and resolve missing YouTube ids
./tests/run_checks.sh                 # offline: build, reject a bad edition, accept a good one
```

Pull before editing, since the daily job pushes to `main` every morning.

## The daily job

[`.github/workflows/daily.yml`](.github/workflows/daily.yml) runs at 14:43 UTC (07:43 PDT, 06:43 PST) and can be started by hand with `gh workflow run daily.yml`. It writes the edition, commits `data/` and `logs/` back to `main`, builds the page, and publishes it to GitHub Pages as `index.html`. A failed run leaves the previous page up and shows red in Actions; nothing is ever published half-built.

The job reaches Claude through Anthropic Workload Identity Federation using GitHub's OIDC token, so the repo holds no API key. Four repo variables, `ANTHROPIC_FEDERATION_RULE_ID`, `ANTHROPIC_ORGANIZATION_ID`, `ANTHROPIC_SERVICE_ACCOUNT_ID` and `ANTHROPIC_WORKSPACE_ID`, name a federation rule that trusts this repo's `main` branch only. Pages must be enabled with GitHub Actions as its source.

A second workflow, [`check-sources.yml`](.github/workflows/check-sources.yml), runs `newsletter.check_sources` on demand.

## Repository layout

| Path | Contents |
|---|---|
| `data/editions/*.json` | One file per edition, and the source of truth for the site |
| `data/threads.json` | Storyline registry with start date, color and active flag |
| `data/sources.yaml` | Pinned feeds and channel ids; edit this to add or remove sources |
| `data/state.json` | Seen-URL ledger covering 60 days, so overlapping fetch windows never repeat an item |
| `templates/` | Page markup, CSS and script that make up the locked design |
| `newsletter/` | The pipeline: `fetch`, `run`, `lint`, `schema`, `build`, `check_sources` and `prompt.md` |
| `logs/run-*.json` | Per-run record of source gaps, validation attempts and token usage; never rendered |
