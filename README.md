# Job Finder

A job search in Claude Cowork, with no code and no server: four Markdown files in a folder
and Claude Cowork with its connectors and web tools. Claude searches when you ask (or on a
schedule), scores each job against your profile, keeps your decisions and learns your
taste from them.

Download the folder:
[job-search-cowork.zip](https://github.com/DanDanelli/job-finder/releases/latest/download/job-search-cowork.zip).
Em português, com o passo a passo para quem não é de TI: [LEIA-ME.md](LEIA-ME.md).

## Files

- `CLAUDE.md`: what Claude does and how (sources, filters, scoring, history, weekly
  review and cleanup).
- `profile.md`: you. A filled-in example; Claude rewrites it from your CV.
- `jobs.md`: the jobs Claude scored and what you decided.
- `rules.md`: what Claude learned from your decisions, once you approve it.
- `panel.html`: an optional web page to see and decide on the jobs from your phone.
  Claude publishes it as a private artifact when you say "create my panel" and keeps
  its database in step with `jobs.md`.

### `profile.md` in detail

Claude writes it with you from your CV, and you can edit it by hand: keep the headings
and field names in English (Claude looks for them), write the values in any language.

- **Top lines:** `Language` (the language Claude talks to you in), `Minimum score to
  show` (lower it to see more jobs), `Maximum job age`, and `Panel` (Claude adds it).
- **About me:** a short summary, the roles you are after (as job ads name them),
  seniority, languages and industries.
- **Skills:** most important first, each with a weight from 1 to 5; heavier skills
  count more in the score.
- **Hard filters:** what drops a job before scoring: where you accept onsite or hybrid
  work, who remote jobs must be open to, work modes, contract types, minimum salary per
  contract type (a job with no salary stays), blocked companies, blocked title words.
- **Preferences:** what weighs on the score. Anything you say you do not want becomes a
  dealbreaker, which caps the score at 40.
- **Searches:** one per line, the term, then `·` and the places. Start with 3 to 5;
  each one costs plan usage.

`jobs.md` and `rules.md` are kept by Claude; their formats are in `CLAUDE.md`. Decide
through Claude or the panel rather than editing `jobs.md`, so dates and reasons stay
in the right format. You can write a rule of your own under `## Approved` in `rules.md`.

## Setup

1. Download and unzip the folder (or clone this repository) somewhere of your own. Your
   data lives in it, so keep it out of any public repository.
2. In Claude, add the connectors you want. Indeed has an official connector (in beta)
   that covers every kind of job; Cowork's web search and web fetch cover the rest.
3. Create a Cowork project on the folder. Cowork should pick up `CLAUDE.md`; if it does
   not, paste its contents into the project's instructions.
4. Say "create my profile" and attach your CV. Review what Claude writes.
5. Say "search jobs". Tell Claude what you think of the results ("save J3, dismiss J5,
   it's an agency"); the reasons are what it learns from.
6. Optionally say "create my panel" and open the link on your phone: decide there,
   and Claude copies the decisions to `jobs.md` at the start of its next task.
7. Optionally schedule "search jobs" in Cowork (every morning, say) and "weekly review"
   on Mondays. The weekly review also keeps `jobs.md` small.

## What to expect

- Filters and deduplication are Claude's judgment, not code: almost always right, not
  guaranteed.
- Coverage depends on the connectors and on what web search finds. LinkedIn and Gupy
  have no official connector; Claude reaches their public pages through web search.
- Each search uses part of your Claude plan's usage, more with more searches and
  sources.

## License

MIT. See [LICENSE](LICENSE).
