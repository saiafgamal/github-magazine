# GitHub Magazine automation (runbook)

Owner: Claude, as a scheduled cloud routine. This replaced the Codex automation `github-top-repo-magazine`, which is paused, on 2026-11-01.
Schedule: Saturday 22:15 Europe/Istanbul (19:15 UTC).
Publishes only to `saiafgamal/github-magazine` on `main`, at the repository root, served by GitHub Pages.

- Index: https://saiafgamal.github.io/github-magazine/
- Issue: https://saiafgamal.github.io/github-magazine/YYYY-MM-DD/
- Source: the GitHub search API through the `gh` CLI. An issue dated D lists repositories created in the 7 days ending D, ranked by stars at publication. There is no dependency on any third-party list. The search result is saved as `automation/data/D.json` so a rebuild is reproducible.

## Files

| File | Purpose |
|---|---|
| `magazine.py` | status / preflight / build / validate (standard-library Python 3.9+) |
| `copy.json` | Reviewed copy, keyed by canonical `owner/repo`: `name`, `category`, `description`, `first_test` |
| `exclusions.json` | Repos reviewed and deliberately left out, with the reason (piracy tooling, credential or subscription abuse, spam waves with abnormal stars, risky first tests) |
| `data/D.json` | Saved search snapshot for issue D |
| `issues.json` | Per-issue index topic line, e.g. `{"2026-10-31": {"topic": "..."}}` |
| `template_head.html`, `template_tail.html` | Issue page shell, taken verbatim from the 2026-10-24 issue |

## Weekly procedure

1. `python3 automation/magazine.py status` lists every Saturday since 2026-05-16 that has no issue folder. Work through them oldest first.
2. Run `python3 automation/magazine.py preflight DATE` for each date.
   - `ready`: go to step 3.
   - `needs_copy`: for each repo in `missing_copy`, read its README on GitHub and add a `copy.json` entry. The entry needs a short factual `description` (what it is and does, with no hype or trend commentary), a bounded `first_test` (one small, disposable, verifiable step), and a `category`. Reuse an existing category: Agent Ops, Open Source, Creative Systems, Infrastructure, Security, Data & Research, Productivity, Business Tools, Code Intelligence. Also add a short `topic` for DATE to `issues.json` (three themes, like "Design skills, SEO audits, agent methods"). Then re-run preflight.
   - `blocked`: `gh` search failed, or fewer than 5 repos remain after exclusions. Issues with 5-12 repos are fine (Saiaf confirmed 2026-11-14), and repos repeated from earlier issues are fine. If the GitHub API returns 403/429/5xx on the canonical-name lookup, the script falls back to the archive name. Do **not** fabricate data or skip repos. Report the exact error and leave that date for the next run.
3. `python3 automation/magazine.py build DATE` writes `DATE/index.html`, validates it (5-12 repo pages plus cover and back, distinct repo links, GitHub search attribution, no visible NaN/undefined/null/None) and updates the root `index.html`. It refuses to overwrite an existing issue. Use `--force` only when Saiaf explicitly asks.
4. Commit only `DATE/index.html`, `index.html`, `automation/data/DATE.json`, and any `automation/exclusions.json`, `automation/copy.json` or `automation/issues.json` changes. Use the message `Publish GitHub magazine DATE`. Push to `main`.
5. Poll `gh api repos/saiafgamal/github-magazine/pages/builds/latest` until the status is no longer `queued` or `building`. If `gh` is unavailable, check the URLs below for HTTP 200 for up to 10 minutes.
6. Verify `https://saiafgamal.github.io/github-magazine/?v=SHA` and `.../DATE/?v=SHA` return HTTP 200 and contain the new issue. If Pages lags, report the commit SHA and build status rather than claiming the page is live.

Report: the issue date(s), written or skipped, the commit SHA, both URLs, and any failures.

## Do not

- Publish anywhere else, push to any other repository, or send messages.
- Edit published issue pages, or change their fonts or design, without an explicit request.
- Weaken the copy gate (every repo needs reviewed copy).

## History

- 2026-10-17 was published (on 2026-10-24) with 10 repos, because the source's weekly section had only 10 that week.
- Earlier issues show "Stars total / None" for repos with no primary language. From 2026-10-31 the generator prints "No primary language".
- Regression check: `build 2026-10-24 --force --generator Codex --no-index` in a scratch copy reproduces the published page byte for byte.

## Source change (2026-11-28)

Saiaf asked that the magazine not be built on someone else's list. The SnailDev archive was replaced by `gh` search. Cards show "Created <date>" instead of a weekly star gain, because GitHub has no weekly-gain API. Before writing copy, read each README and add spam, piracy-tooling or abusive repos to `exclusions.json` with a reason; the top of a raw star ranking is often a spam wave.
