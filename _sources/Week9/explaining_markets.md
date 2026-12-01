# The Explaining Markets Competition

[Explaining Markets](https://explainingmarkets.ai) is a live competition run
by Ralph Koijen and Bradford Levy at Chicago Booth, with Optiver. When a
company announces its quarterly earnings, the organizers send the event to a
server you run. Within five minutes, you send back one number: how you think
the stock will react the next day, compared with every other announcement of
the quarter.

The competition is the benchmark in their paper, "Assessing the Benefits of
Optimized Agentic AI Systems for Asset Pricing"
([SSRN 6474601](https://ssrn.com/abstract=6474601), 2026), which asks how
much of a stock's move around its earnings announcement AI systems can
explain, when earnings surprises explain only about 5%. Historical tests
cannot answer this well, because a language model may have read the returns
it is asked to predict, and markets may adapt to patterns once they are
found; predictions made in real time, before the outcome exists, avoid both
problems. The paper finds that the best-tuned AI systems more than double
the variation in returns that earlier research explains.

<img src="assets/explaining_markets/optiver_logo.png" alt="Optiver logo" class="wordmark-logo"/>

```{admonition} Objective
:class: tip
Build an entry to a live prediction competition with the tools of this
course, and see that an entry is a data pipeline with a model at the end.

On this page we go through how the competition works, how our entry gets its
data from WRDS without using anything that was not yet known, and how it is
served and updated. Along the way you will learn the vocabulary of
point-in-time data, which applies to any pipeline that feeds a live model.
```

![The Explaining Markets home page: "Explaining markets, in real time", an open quarterly competition, with Q4 2026 scoring from October 12 through December 15.](assets/explaining_markets/em_homepage.png)

## How the competition works

- **The event.** A company announces its quarterly earnings. The organizers
  post a signed message (a *webhook*) to the web address of your server, with
  the stock's ticker and a link to materials about the announcement: facts
  from the earnings call, a written preview, and option-implied statistics.
- **The answer.** A number from 0 to 1 for the stock's *reaction*: its
  return on the first trading day after the news (the same day, if the
  announcement comes before the market closes), minus the market's return
  that day. Zero means the worst reaction of the quarter, one the best. You
  are ranking the announcement against all of the quarter's announcements, a
  few thousand.
- **The deadlines.** Your server has 20 seconds to acknowledge the message,
  then 5 minutes to submit. Only the first answer counts.
- **The score.** The *earnings surprise* is the company's reported earnings
  per share minus what analysts expected, scaled by the price. It already
  explains part of every reaction, so the organizers measure only what you
  add to it: they regress the rank of the reactions on the rank of the
  surprises, add your predictions, and score the gain in R² (written ΔR²).
  A constant scores zero. A random number scores about 1/N, where N is the
  number of announcements in the quarter, because an extra regressor never
  lowers R².
- **The rule.** Every event has a *knowledge cutoff*, the market close just
  before the announcement. Nothing dated after it may be used, anywhere in
  your pipeline.
- **Entry.** Free, up to five submissions per person. Prizes (\$7,500 this
  quarter) go to U.S. residents 18 or older.

On the leaderboard at the end of November 2026, the leading entries scored a
ΔR² of about 0.2.

### The webhook and the answer

The webhook is a small JSON message. This one is the sample event in the
organizers' starter, with some fields left out:

```json
{
  "event_id": "11111111-1111-1111-1111-111111111111",
  "event_type": "EARNINGS_RELEASE",
  "event_datetime": "2026-01-15T21:00:00Z",
  "focal_assets": [{"identifier_type": "TICKER", "identifier_value": "AAPL"}],
  "information_url": "https://example.test/disclosure",
  "prediction_deadline": "2026-01-15T21:05:00Z"
}
```

The `information_url` returns the materials for the event as a JSON bundle
of up to three items. Here is the shape, with made-up contents for a company
called Acme. The field names are those of the organizers' published events:

```json
{
  "schema_version": "1.0",
  "event_id": "11111111-1111-1111-1111-111111111111",
  "generated_at": "2026-10-05T21:30:00Z",
  "items": [
    {
      "id": "earnings-call-facts",
      "kind": "facts",
      "source": "earnings_call",
      "media_type": "application/json",
      "content": ["Revenue rose 12% year over year.",
                  "Full-year guidance was raised.",
                  "..."]
    },
    {
      "id": "earnings-preview",
      "kind": "text",
      "source": "claude_code_web_research",
      "media_type": "text/markdown",
      "content": "# Acme (ACME) — Q3 FY2026 Earnings Preview\n\n## Consensus Estimates\nEPS $1.20\n..."
    },
    {
      "id": "option-implied-stats",
      "kind": "stats",
      "source": "option_market",
      "media_type": "application/json",
      "content": {
        "as_of": "2026-10-05T19:36:12Z",
        "methodology": "v1",
        "implied_earnings_volatility": {"value": 0.0847, "status": "ok"},
        "implied_absolute_earnings_move": {"value": 0.0676, "status": "ok"},
        "skew_25_delta": {"value": -0.0412, "status": "ok"}
      }
    }
  ]
}
```

Every event has the facts. The preview and the option statistics come with
only some: in the third quarter of 2026, about 58% of events had a preview
and 43% had option statistics, and earlier quarters had facts alone.

- **Facts** are about ten short statements summarizing the earnings call: what the
  company reported and what it said about the future.
- **The preview** is a written research note, prepared before the
  announcement, with the consensus estimates and what analysts are watching.
- **The option-implied statistics** come from the stock's options before the
  announcement. The implied absolute earnings move is the size of the move
  the option market expects on the announcement, here 6.8%, without its
  direction. The implied earnings volatility is the same expectation as a
  volatility, and the 25-delta skew compares the prices of out-of-the-money
  puts and calls, a sign of which way the market fears the move.

The bundle is the one input dated after the knowledge cutoff that you may
use, because it is the announcement you are asked to interpret. The
organizers' starter passes all three items to a language model. Our entry
reads none of them (see "Our entry" below); the option-implied
statistics are numbers, though, and could enter a model like ours directly.

The answer is one number for each ticker in `focal_assets`:

```json
[{"identifier_value": "AAPL", "predicted_percentile": 0.53}]
```

### How the score is computed

Index the announcements of one quarter by $i = 1, \dots, N$. For
announcement $i$:

- $\tau_i$ is the knowledge cutoff, the last close before the announcement,
  and $d_i$ the effective day, the day whose return is scored.
- $y_i = R_{i,d_i} - R_{m,d_i}$ is the reaction: the stock's price return on
  $d_i$ minus the market's (VTI's). Our data calls it `car1`.
- $s_i = (E_i - \bar{E}_i) / P_{i,\tau_i}$ is the earnings surprise: reported
  earnings per share $E_i$ minus the analysts' consensus $\bar{E}_i$, divided
  by the price at the cutoff.
- $p_i \in [0, 1]$ is your prediction.

The organizers turn the reaction and the surprise into ranks within the
quarter, from 0 for the lowest to 1 for the highest:

$$
u_i = \frac{\operatorname{rank}(y_i) - 1}{N - 1}, \qquad
v_i = \frac{\operatorname{rank}(s_i) - 1}{N - 1}.
$$

They fit two regressions across the quarter's announcements, one without
your predictions and one with them,

$$
u_i = a + b\, v_i + \varepsilon_i
\qquad\text{and}\qquad
u_i = a' + b'\, v_i + c\, p_i + \varepsilon'_i,
$$

and your score is the gain in fit:

$$
\Delta R^2 = R^2_{\text{with } p} - R^2_{\text{without } p} \;\ge\; 0.
$$

A constant $p_i$ adds nothing, so $\Delta R^2 = 0$. A random $p_i$ adds
about $1/N$ by chance. Predicting the surprise earns nothing, since $v_i$ is
already in both regressions. To score, $p_i$ has to explain some of the
variation in $u_i$ that $v_i$ does not.

The reactions are ranked, but the predictions are not: $p_i$ enters the
regression as a number. Adding the same amount to every $p_i$, or
multiplying every $p_i$ by the same nonzero number, leaves the score
unchanged. Other changes generally move it, even ones that keep the order:
submitting $p_i^3$ in place of $p_i$ keeps every announcement in its place
but changes the gaps between them, and so the fit. Since $u_i$ is spread
evenly from 0 to 1, the best prediction is your best guess of the rank
$u_i$ itself, spaced like a rank.

## Our entry

<img src="assets/explaining_markets/wrds_logo.svg" alt="Wharton Research Data Services logo" class="wordmark-logo"/>

There are two starting points:

- **The organizers' starter, which uses an LLM:**
  <https://github.com/explaining-markets/starter-modal>. Deploy it with an
  OpenAI key, and for each announcement it asks an OpenAI model for the
  percentile. Without a key it answers 0.5 to every event, which scores
  zero.
- **Our class's starter, which uses no LLM, built from WRDS data:**
  <https://github.com/finm-32800/case_study_explaining_markets>. It keeps
  the organizers' server and replaces its `predict` with a small model fed
  by a data pipeline. This chapter walks through it, and you can copy it.

```{admonition} Not a winning entry
:class: note
Our entry scores a ΔR² of about 0.008 per quarter in the backtest. The
leading live entries, which read the announcement with language models,
score about 0.2. Using language models well is the subject of FINM 33200.
```

The entry is built from two WRDS databases. **CRSP** gives the daily stock returns: the reactions $y_i$ we are
scored on, and the price history our inputs are built from. It is the same
daily file, with the same common-stock filter, as HW 1. **I/B/E/S**
(Institutional Brokers' Estimate System) is new. It records analysts'
forecasts of each company's earnings and the earnings the company reported,
with the date and time of each announcement, so it gives us the calendar of
events and the surprise $s_i$. I/B/E/S identifies a company by its own ticker
and CRSP by its PERMNO, so the case study joins them through a link table
that WRDS maintains, as HW 1 joined CRSP to Compustat.

One row of the resulting event table, for Apple's announcement of July 30,
2026, made at 4:31 pm, after the close:

| event_id | ticker | announced | cutoff $\tau_i$ | effective day $d_i$ | $y_i$ (`car1`) | $s_i$ |
|---|---|---|---|---|---|---|
| 14593_20260731 | AAPL | 2026-07-30 16:31 | 2026-07-30 close | 2026-07-31 | −0.079 | 0.00006 |

Among the quarter's 3,114 announcements, that reaction ranks at $u_i = 0.17$
and the surprise at $v_i = 0.35$.

### The inputs

The entry describes each announcement by seven numbers, its *inputs*. We
number them $j = 1, \dots, 7$, as in the table below, and write $x_{ij}$ for
input $j$ of announcement $i$. The first subscript says which announcement,
the second which input: $x_{i4}$ is the volatility of announcement $i$, and
$x_{i7}$ its last surprise. Every price input is measured at the *as-of date* $a_i$, five
trading days before the cutoff $\tau_i$, because the live source of prices
runs a few days behind (the next section explains why). With $r_{i,t}$ the
stock's daily return and $r_{m,t}$ VTI's:

| $j$ | Input | Definition |
|---|---|---|
| 1 | 12-month run-up | $\prod_{t} (1 + r_{i,t}) - \prod_{t} (1 + r_{m,t})$ over the 252 trading days ending at $a_i$ |
| 2 | 1-month run-up | the same, over 21 trading days |
| 3 | Size | $\log$ of market value at $a_i$ |
| 4 | Volatility | standard deviation of $r_{i,t}$ over the 63 trading days ending at $a_i$ |
| 5 | Last reaction | $y$ at the stock's previous announcement |
| 6 | Average reaction | mean of $y$ over its previous four announcements |
| 7 | Last surprise | $s$ at its previous announcement, if announced at least 60 days before $\tau_i$ |

The inputs are on very different scales: a run-up of 0.3, a log market value
of 22, a volatility of 0.02. Before the model sees them, each one is replaced
by its *percentile*: where the value falls among all the values of that input
in the training sample.

Take Apple's volatility, $x_{i4} = 0.0173$ (a daily standard deviation of
about 1.7%).
Line up the volatilities of every announcement in the training sample from
lowest to highest. 25.3% of them are at or below 0.0173, so Apple's volatility
is at the 25th percentile, and its percentile is $0.253$. We then subtract
one half, so that the middle of the sample is zero:
$0.253 - 0.5 = -0.247$. Apple's stock is calmer than most.

Each input gets its own ranking, because each has its own range of values.
The same number, 0.017, is low for a volatility, about the 24th percentile,
but above the middle for a one-month run-up, about the 63rd. So the
percentile of input $j$ is taken among the training values of input $j$
only. In symbols:

$$
z_{ij} = \hat F_j(x_{ij}) - \tfrac12 ,
\qquad
\hat F_j(x) = \frac{\#\{\text{training announcements whose input } j \le x\}}{\#\{\text{training announcements}\}} .
$$

$\hat F_j$ is the *empirical distribution function* of input $j$: give it a
value and it returns the share of training announcements whose input $j$ is
at or below that value, a number from 0 to 1. There are seven of them,
$\hat F_1, \dots, \hat F_7$, one per input; the subscript $j$ says which.
For Apple's volatility, $z_{i4} = \hat F_4(0.0173) - \tfrac12 = 0.253 - 0.5 = -0.247$. So every $z_{ij}$ lies between $-\tfrac12$ (the
lowest value seen in training) and $+\tfrac12$ (the highest), whatever the
input's units. A missing input is set to zero, the middle.

Percentiles do two things. One extreme stock, with a run-up of 500%, counts
no more than any stock in the top percent, so it cannot dominate the fit. And
the server can compute them live: it stores 1,001 evenly spaced percentiles
of each input from the training sample and looks up where a new value falls.

### The model

The score rewards only what the surprise does not explain, so the model is
fit to that part. Within each training quarter, the residual of the reaction's
rank on the surprise's rank is

$$
e_i = u_i - (\hat a_q + \hat b_q\, v_i),
$$

from the first of the organizers' two regressions, run on that quarter alone.
A ridge regression fits $e_i$ on the seven ranked inputs,

$$
\hat\beta = \arg\min_{\beta_0,\,\beta}\; \sum_{i \in \text{train}}
\bigl(e_i - \beta_0 - z_i^\top \beta\bigr)^2 + \lambda \lVert \beta \rVert^2 ,
\qquad \lambda = 10,
$$

where the penalty $\lambda \lVert \beta \rVert^2$ keeps the coefficients
small. The training sample is every announcement whose effective day is at
least 60 days before the quarter being predicted. The prediction adds the
fitted residual to the middle rank:

$$
p_i = \tfrac12 + \hat\beta_0 + z_i^\top \hat\beta ,
$$

kept between 0.01 and 0.99.

### An example prediction

For Apple's announcement, the served model computes:

| Input | $x_{ij}$ | $z_{ij}$ | $\hat\beta_j$ | $\hat\beta_j z_{ij}$ |
|---|---|---|---|---|
| 12-month run-up | 0.323 | +0.341 | +0.0084 | +0.0029 |
| 1-month run-up | 0.090 | +0.353 | −0.0116 | −0.0041 |
| Size | 22.27 | +0.499 | +0.0295 | +0.0147 |
| Volatility | 0.017 | −0.247 | −0.0366 | +0.0090 |
| Last reaction | 0.029 | +0.206 | +0.0118 | +0.0024 |
| Average reaction | 0.006 | +0.083 | +0.0033 | +0.0003 |
| Last surprise | 0.0002 | −0.091 | −0.0676 | +0.0062 |
| **Sum** | | | | **+0.0314** |

With $\hat\beta_0 \approx 0$, the prediction is $p_i = 0.5 + 0.0314 = 0.53$:
slightly better than the median announcement, mostly because Apple is very
large and its returns are calm. The actual reaction ranked at $u_i = 0.17$,
so this one went the wrong way. No single prediction says much; a ΔR² is
computed over the whole quarter. Tested on every quarter from 2016 to 2026,
this model scores a ΔR² of about 0.008 per quarter, against 0.0003 for a
random number. It reads nothing from the earnings call; that is the job of a
language model, which is where the leaders' 0.2 comes from.

Most of the pipeline is something you have built before:

| Piece of the entry | Where you learned it |
|---|---|
| CRSP daily returns, and a join through a WRDS link table | HW 1 |
| A `doit` pipeline: pull, build, test, notebooks | week 2 |
| A job that runs every day by itself | weeks 4 and 5, HW 3 |
| `uv` and a lock file | week 5 |
| Cutoff dates committed in `settings.py` | week 6 |

The three guides build it step by step:
[the event, the cutoff, and the score](../notebooks/_01_the_competition_ipynb.ipynb);
[point-in-time features and a walk-forward backtest](../notebooks/_02_point_in_time_features_ipynb.ipynb);
and [recording experiments and updating a live model](../notebooks/_03_tracking_and_updating_ipynb.ipynb).

## Point-in-time data

A backtest that uses one number the server could not have had promises a
score the live entry never gets. So the question for every input is: would
this exact number have existed, somewhere my server can reach, at the cutoff?
These terms make that question precise:

| Term | Meaning |
|---|---|
| **Knowledge cutoff** | The market close just before the announcement. |
| **Publication lag** | How long a source takes to show a fact. CRSP's daily file runs about two months behind; I/B/E/S on WRDS, one to three months. |
| **Point-in-time** | A value as it was known on a date, not as the database shows it today. |
| **As-of join** | Join each event to the latest value dated at or before some day (`pd.merge_asof`). |
| **Look-ahead bias** | Using something that was not yet public. |
| **Vintage** | A value as first published. Some databases overwrite old values with corrections, so today's copy is not what anyone knew then. |
| **Servable feature** | An input you can compute at the moment of the event, from a source you can reach then. |
| **Train-serve skew** | An input computed one way in the backtest and another way live. |
| **Walk-forward backtest** | Train on the past, predict the next quarter, score it, step forward. |

CRSP's two-month lag means the live server cannot use CRSP for recent prices.
It uses Compustat's daily prices instead, also on WRDS, which run only a few
days behind. The backtest builds in that lag: every price input is taken five
trading days before the cutoff. The previous quarter's surprise is used only
once it is 60 days old, since WRDS updates I/B/E/S monthly. And the entry uses
no financial statements from Compustat at all, because WRDS's copy is a later
vintage, with past quarters restated.

![A time line of one event. Everything before the knowledge cutoff may be used. A price input is taken five trading days before the cutoff; the previous announcement's surprise only once I/B/E/S would have published it, about 60 days later. The announcement comes after the cutoff, and the scored return is the next trading day's.](assets/explaining_markets/cutoff_timeline.svg)

*One announcement made after the close, with time running left to right.
Everything in the green zone, before the knowledge cutoff, may be used. Each
bracket is a publication lag.*

Dates need checking too. Each link between an I/B/E/S ticker and a PERMNO has
an end date, and WRDS gives every link still open when it rebuilds the table
that rebuild's date: December 31, 2025, in our copy. A join that keeps only
links valid on the announcement date silently drops every announcement of
2026. The case study treats such links as still open. In the same way, the
last announcement in WRDS's copy of I/B/E/S was August 20, 2026, so a live
entry can use last quarter's surprise but never this quarter's.

## Serving and updating the model

<img src="assets/explaining_markets/modal_logo.svg" alt="Modal logo" class="wordmark-logo"/>

Every entry is served through the organizers' starter. It handles the
webhook: it checks the signature, acknowledges the event, calls a function
`predict(event)`, and submits the answer. It runs on
[Modal](https://modal.com), a service that runs Python functions in the
cloud on demand. The starter's own `predict` asks an OpenAI model. Our entry
keeps everything else in the starter and replaces that one function.

Our entry's code, in the case study repository:

- [`src/`](https://github.com/finm-32800/case_study_explaining_markets/tree/main/src) builds the backtest and the model, run with
  `uv run doit`;
- [`src/build_live_features.py`](https://github.com/finm-32800/case_study_explaining_markets/blob/main/src/build_live_features.py)
  is the nightly job that prepares the live inputs;
- [`serving/predict.py`](https://github.com/finm-32800/case_study_explaining_markets/blob/main/serving/predict.py) is our `predict`,
  which replaces the starter's, and
  [`serving/README.md`](https://github.com/finm-32800/case_study_explaining_markets/blob/main/serving/README.md) gives the steps to
  deploy it with the starter.

Five minutes is too short to pull data from WRDS or fit a model, so in our
entry all of that happens earlier, on three schedules:

![Three lanes. Research: WRDS, then uv run doit, then summary.csv, then model.json, promoted and deployed by hand. Nightly: Compustat prices, then doit live_features, then a Modal volume. Live: the competition's webhook, a Modal web endpoint, then predict(event), then the submission.](assets/explaining_markets/two_clocks.svg)

*Each lane runs on its own schedule. The arrows between lanes are the only
hand-offs: the nightly table, stored in a Modal volume (a folder in Modal's
cloud that the server reads), and the model, which we deploy by hand.*

- **Research**, when we change the model: `uv run doit` pulls CRSP and
  I/B/E/S, builds the inputs, tests every model, and writes the chosen one to
  `model.json`.
- **Nightly**: `doit live_features` builds the same seven inputs for every
  stock from Compustat's daily prices and uploads the table to Modal. It runs
  from `cron` on our own machine, since WRDS asks for a second login factor
  that a GitHub Actions runner cannot give.
- **Live**, when a company reports: `predict` looks the ticker up in last
  night's table and applies `model.json`. It takes milliseconds.

With dozens of pipelines that depend on one another, coordinating schedules
like these is the job of an orchestrator such as Apache Airflow. Here, `doit`
and one `cron` line are enough.

The research lane tests a dozen versions of the model and records each one:
its settings in the code, its score in every quarter in
`_output/backtest/`, and the git commit and a fingerprint of the data it
used, since two models can only be compared if they saw the same data.
Guide 03 reads that record, and three lessons come out of it:

- **Fit the model to what is scored.** The score ignores the part of the
  reaction the surprise explains. A ridge regression fit to the remainder
  beats the same regression fit to the whole reaction.
- **The leaderboard is noisy.** Scored on random draws of 500 announcements,
  as early in a quarter, the same model's score varies by about 0.008, as
  much as the model is worth. With 2,500, a full quarter, it still varies by
  about 0.0034. Trust differences that hold over many quarters of the
  backtest, not the leaderboard.
- **Refit each quarter.** A model fit once, on 2014 to 2018, scores 0.0074
  instead of 0.0084 and does worse in most quarters. The inputs change every
  night; the recipe can change rarely.

## Next quarter

The organizers' starter asks an OpenAI model to read the announcement's
materials and give a percentile. Our `predict` can blend that answer with its
own: set an OpenAI key in the server's settings and `EM_LLM_WEIGHT` to the
weight on the language model. Using language models well is the subject of
FINM 33200 next quarter.

Scoring for this quarter ends December 15, and dates for 2027 are not posted
yet. To be ready, sign up at [explainingmarkets.ai](https://explainingmarkets.ai),
deploy the organizers' [starter](https://github.com/explaining-markets/starter-modal)
and send yourself the test event, and work through their
[examples](https://github.com/explaining-markets/examples), which include the
archive of past events and the scoring code. Then bring your own pipeline:
any data you can make point-in-time is a candidate input.
