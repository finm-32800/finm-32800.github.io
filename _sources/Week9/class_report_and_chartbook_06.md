# The Class Report and ChartBook 0.6

**{download}`Download the class report (PDF, 104 pages, 14 MB) <assets/class_report/class_report_autumn_2026.pdf>`**

[![The cover of the class report, "The Economy & Financial Markets, Autumn 2026," next to Exhibit 43, on the ten-year minus two-year Treasury spread, built from the FTSFR yield-curve pipeline and FRED.](assets/class_report/report_pages.png)](assets/class_report/class_report_autumn_2026.pdf)

*The cover, and one of the report's exhibits. Exhibit 43 reads the FTSFR
yield-curve pipeline through a pin and FRED directly.*

HW 4 ended with the class report merged. Today we look at the finished
report, and at the release of ChartBook that fixes the problem many of you
hit while building it.

```{admonition} Objective
:class: tip
See the finished class report, learn what ChartBook 0.6.0 changes about the
problems you hit while building it, and, if you want, upgrade your own
repositories.
```

## The finished class report

The report has about eighty exhibits, roughly one from each of you. Some read
series from FRED directly. The rest read 30 pipelines through pinned ChartBook
dependencies: six from the [FTSFR](https://github.com/ftsfr) and twenty-four
of yours. In a clean clone of
[finm-32800/finm_midterm_report](https://github.com/finm-32800/finm_midterm_report),
`uv run doit` fetches each of those pipelines at its pinned version and
builds every exhibit, the PDF, and the site. We open it together in class.

## What is new in ChartBook 0.6.0

ChartBook 0.6.0 came out November 30, and everything in this course now uses
it. The release is mostly about making ChartBook simpler to use. The full
list is in the
[changelog](https://backofficedev.github.io/chartbook/changelog.html).

### Pins a rebuild can meet

In HW 4, many builds stopped because a rebuild of an upstream pipeline did
not match the report's pin. A pin was a hash of a file's bytes, and two
builds of the same table rarely have the same bytes.

A pin now records the table's last date, its `as_of`, and a hash of its rows
for each period up to that date. Week 8's
[Pins That a Rebuild Can Meet](../Week8/pins_that_a_rebuild_can_meet.md)
worked through the design; 0.6.0 releases it. Three cases:

| What changed in your rebuild | Is the pin met? |
|---|---|
| New rows after `as_of` | Yes. Newer rows are not part of the pin |
| The same rows in other bytes | Yes. The hash is of the rows, not the file |
| An old value was revised by the source | No. ChartBook names the period that changed |

So new data is expected, but a changed past is reported.

The pin also decides what you read. `data.load` gives exactly the pinned
rows, up to `as_of`, even if your store holds newer ones, so the report
reads the same data on every machine. `data.as_of` says where that is:

```python
from chartbook import data

ref = "ftsfr/fed_yield_curve:ftsfr_treas_yield_curve_zero_coupon"
curve = data.load(ref, format="pandas")  # the pinned rows only
data.as_of(ref)                          # their last date, e.g. 2026-10-30
```

To read the newest data instead, build and snapshot the upstream again, then
move the pin with `chartbook pin --update`. `data.load` then returns
everything up to the new `as_of`, and the change to `chartbook.lock` shows
in your diff.

### Finding missing upstream pipelines

The other half of HW 4 was finding missing upstreams one failure at a time.
Now `chartbook run` lists every pipeline you are missing, with the commands to
build them, in order:

```text
$ chartbook run
ftsfr/report cannot be built yet: 2 pipelines it reads are not in the store.
Build them in this order, with the commands below, one at a time.

1. ftsfr/he_kelly_manela at 7802799    https://github.com/ftsfr/he_kelly_manela
     git clone https://github.com/ftsfr/he_kelly_manela /work/he_kelly_manela
     git -C /work/he_kelly_manela checkout 7802799a41c2
     chartbook run --snapshot --project-dir /work/he_kelly_manela
2. ftsfr/fed_yield_curve at 0db8051    ../fed_yield_curve; reads 1 above
     git -C /work/fed_yield_curve checkout 0db8051e3f7b
     chartbook run --snapshot --project-dir /work/fed_yield_curve
```

### Four commands

| Command | What it does |
|---|---|
| `chartbook run` | Build this pipeline. |
| `chartbook snapshot` | Make this build what other pipelines read. |
| `chartbook pin --update` | Take newer snapshots of what this pipeline reads. |
| `chartbook catalog open` | Browse everything in your store. |

### A new catalog

`chartbook catalog open` opens a site over everything in your store. It
starts with what was worked on lately:

![The ChartBook 0.6 catalog's front page: a sidebar with Charts, Data, Files, Pipelines and Lineage; counts of pipelines, charts, datasets and snapshots; and the pipelines most recently worked on.](assets/explaining_markets/chartbook06_catalog.png)

Every dataset and chart has one page with its description, columns, first
rows, where it came from, and how it has changed:

![The catalog page of the FTSFR zero-coupon Treasury yield curve: its rows, columns, size and date range; tabs for overview, columns, preview, use and versions; the write-up; and a provenance panel naming the source, the provider, and the content hash.](assets/explaining_markets/chartbook06_dataset_page.png)

*The FTSFR zero-coupon yield curve, one of the datasets the class report
pins.*

### Other changes

- **`chartbook install agents`** teaches your coding agent (Claude Code,
  Cursor, Codex) how to use ChartBook.
- **`chartbook trust`.** ChartBook will not build a folder you cloned until
  you trust it.
- **Renamed:** `chartbook build` is now `chartbook docs build -f`, and
  `chartbook pin --frozen` is now `chartbook pin --check`.

**Read more:**
[quickstart](https://backofficedev.github.io/chartbook/getting-started.html),
[exploring a catalog](https://backofficedev.github.io/chartbook/tutorials/explore-a-catalog.html),
[linking pipelines together](https://backofficedev.github.io/chartbook/guide/depending-on-pipelines.html).

## Upgrading your repositories

If your final project builds today, leave it as it is until after your
presentation. For any other repository:

1. Install it: `uv add "chartbook>=0.6.0"`, or `pip install -U "chartbook>=0.6.0"`.
2. Rename `chartbook build` and `chartbook pin --frozen` wherever you use them.
3. If there is a `chartbook.lock`, run `chartbook pin` once to rewrite it in
   the new format. No pin moves.
4. Run `chartbook trust`, then build and test before you commit.

If you use a coding agent, you can paste this into it from the root of the
repository:

```text
Upgrade this repository to ChartBook 0.6.0 on a new branch.
1. Require chartbook>=0.6.0 wherever it is pinned. With a uv.lock, use
   `uv add "chartbook>=0.6.0"`; otherwise pip install it.
2. Replace `chartbook build` with `chartbook docs build -f`,
   `chartbook browse` with `chartbook docs open`, and
   `chartbook pin --frozen` with `chartbook pin --check`, in dodo.py,
   scripts, READMEs, and .github/workflows.
3. If there is a chartbook.lock, run `chartbook pin` once, then
   `chartbook pin --check`. Do not run `chartbook pin --update`.
4. Run `chartbook trust` here. In any workflow that renders a ChartBook
   site, add `chartbook trust --render .` before the build.
5. Run the build and the tests. Show me the diff and the result. Do not
   commit or push.
```
