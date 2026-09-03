# Chapter 7: Open Source Contribution Pipeline

The profile includes a generated view of merged pull requests to repositories not owned by `arnabnandy7`. A compact summary appears in `README.md`, while `docs/contributions.md` contains the complete quest log.

## Entry point

The `Update Readme File` workflow runs the generator before it renders the other dynamic sections:

```yaml
- name: Update open source contributions
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: bash scripts/generate_contributions.sh
```

The token authenticates GitHub API requests and gives the job a more practical search rate limit. The workflow grants `contents: write` because the generated README and quest log are committed back to the repository.

## Collecting merged pull requests

`scripts/generate_contributions.sh` starts with this GitHub issue-search query:

```bash
base_query="is:pr is:merged author:${USERNAME} -user:${USERNAME}"
```

The generator:

1. Requests up to 100 results per page.
2. Paginates until each result window is complete.
3. Recursively divides the search into date windows if GitHub's search result ceiling is exceeded.
4. Deduplicates items by GitHub ID.
5. Excludes repositories owned by the profile user as an additional guard.
6. Sorts results by `closed_at` in descending order, which represents the merge time for these merged pull requests.

Temporary API responses are created inside a `mktemp` directory and removed by a shell `trap`, so search payloads do not become repository artifacts.

## Two generated views

The full list is written to `docs/contributions.md` as a Markdown table with repository, pull request, and merge-date columns. It is ordered newest merge first.

The README receives a smaller summary at the exact `[contribution_summary]` placeholder. The summary groups contributions in two ways:

- Top 10 organizations or users, by merged pull-request count.
- Top 15 repositories, by merged pull-request count.

Both grids include owner avatars and links to filtered GitHub pull-request searches. A link beneath them opens the complete quest log.

```mermaid
flowchart LR
    A[GitHub Search API] --> B[Paginate and split date windows]
    B --> C[Deduplicate, filter owned repos, sort by merge time]
    C --> D[Group by owner and repository]
    D --> E[README contribution summary]
    C --> F[Complete docs/contributions.md table]
```

## Safety and failure behavior

The script uses `set -euo pipefail` and `curl --fail-with-body`, so request or processing failures stop generation instead of silently producing misleading output. It also verifies that the README placeholder exists before replacing it. After all sections are rendered, `scripts/render_readme.sh validate` checks that none of the known placeholders remain.

## Running it locally

From the source repository root:

```bash
cp README.md.template README.md
GITHUB_TOKEN=your_token bash scripts/generate_contributions.sh
```

`CONTRIBUTIONS_USERNAME` can override the default username for testing. Running the entire README workflow locally also requires the cached JSON inputs and the tools used by the scripts (`bash`, `curl`, `jq`, `perl`, and standard Unix utilities).

## Related assets

Contribution data also appears visually through `contributor-graph.yml`. Once per day, the `cyprieng/github-breakout` action regenerates `images/breakout-light.svg` and `images/breakout-dark.svg`; the README selects the appropriate version with a `<picture>` element based on the viewer's color scheme.

This pipeline keeps detailed contribution history out of the already-large profile README while still presenting useful aggregate activity at a glance.
