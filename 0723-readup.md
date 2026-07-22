~~~
Both ingest fixes are in and correctly ordered — checks now guard the write. That file is done; leave it alone until M5.

**Where does `apply_screen` get called?** Same answer as every "where do I call it": scratch file while proving (step 2's assert), then its permanent home — **inside the API endpoint**. You'll see it on line 4 of `api.py` below. Here's everything from step 3 onward.

---

# M3 — remaining steps

## Step 3 — screen as a file (~20 min)

Create `screens/trend_template_lite.json`:

```json
{"name": "trend_template_lite", "logic": "ALL", "filters": [
  {"metric": "close_vs_sma_10", "op": ">",  "value": 0},
  {"metric": "close_vs_sma_50", "op": ">",  "value": 0},
  {"metric": "rs_rating",       "op": ">=", "value": 70}
]}
```

Prove it loads (scratch): `Screen.model_validate_json(Path("screens/trend_template_lite.json").read_text())` → same assert as step 2. **Done when:** JSON file produces identical hits to hardcoded.

## Step 4 — `api.py` (~60 min) — apply_screen's permanent home

```python
from pathlib import Path
from fastapi import FastAPI, HTTPException
from engine import Screen, apply_screen
from signals import compute_all          # your load→add_smas→...→rs_rating chain, extracted into one function

app = FastAPI(title="screener")
_cache = {}

def get_latest():                        # step 5 lives here, see below
    ...

@app.post("/screen")
def run_screen(screen: Screen):                      # ← pydantic validates the body
    hits = apply_screen(get_latest(), screen)        # ← THE call site
    return hits.to_dict(orient="records")

@app.get("/screens")
def list_screens():
    return [p.stem for p in Path("screens").glob("*.json")]

@app.get("/signals/{ticker}")
def ticker_signals(ticker: str):
    latest = get_latest()
    row = latest[latest.ticker == ticker.upper()]
    if row.empty:
        raise HTTPException(404, f"{ticker} not found")
    return row.to_dict(orient="records")[0]
```

One prerequisite refactor: your `__main__` chain in signals.py becomes a named function `compute_all()` returning the full df — `__main__` and the API both call it. Run `uv run uvicorn api:app --reload` → open `/docs` → execute your screen from the browser. **Done when:** the JSON screen returns hits over HTTP.

## Step 5 — cache (~30 min)

```python
def get_latest():
    version = max(p.name for p in Path("data/prices").glob("date=*"))
    if _cache.get("version") != version:
        df = compute_all()
        _cache.update(version=version,
                      latest=df[df.date == df.date.max()])
    return _cache["latest"]
```

**Done when:** first `/screen` call takes seconds, second returns instantly; after a re-ingest, first call is slow again (prove all three).

---

# M4 — Tests + CI (~4 hrs)

**The idea:** freeze known-good behavior so future changes can't silently break it, and make a robot check on every push.

## Step 1 — golden sample (~30 min)
Scratch script: slice 5 tickers × ~300 days from real data → `tests/data/golden.parquet` (committed — it's small and it's an *input decision*). **Why:** tests must run offline, fast, forever-stable — never against live Yahoo.

## Step 2 — `tests/test_signals.py` (~60 min)

```python
import pytest, pandas as pd
from signals import add_smas

@pytest.fixture                      # fixture = shared setup, built once per test
def golden():
    return pd.read_parquet("tests/data/golden.parquet")

def test_sma_matches_hand_computation(golden):
    one = golden[golden.ticker == "AAPL"].sort_values("date")
    out = add_smas(one, windows=(10,))
    expected = one["close"].iloc[0:10].mean()        # by hand, row 10
    assert out["sma_10"].iloc[9] == pytest.approx(expected)   # approx = float tolerance

def test_warmup_nans(golden):
    out = add_smas(golden, windows=(10,))
    assert out.groupby("ticker", observed=True)["sma_10"].apply(lambda s: s.isna().sum()).eq(9).all()
```

Also: rs_rating distribution test (median ≈ 50). **The star test — lookahead:** compute signals on the golden data, then on golden *truncated* at date T; assert values *at* T are identical. If they differ, some signal is reading the future — the exact bug that invalidates backtests.

## Step 3 — `tests/test_engine.py` + `test_api.py` (~60 min)
Engine: `@pytest.mark.parametrize` over each op; ALL vs ANY; and *the rejection test* — `Screen.model_validate({"op": "banana", ...})` raises `ValidationError`. API: FastAPI's `TestClient` (fake HTTP, no server): POST valid screen → 200, garbage → 422, unknown ticker → 404.

## Step 4 — CI (~45 min): `.github/workflows/ci.yml`

```yaml
name: ci
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v4
      - run: uv sync
      - run: uv run ruff check .
      - run: uv run pytest
```

**Done when:** you push a commit, watch the green check appear on GitHub — then *deliberately break a test, push, watch it go red*, revert. Seeing it catch you is the point.

---

# M5 — Cloud + monitoring (~6 hrs)

**The idea:** the pipeline stops living on your laptop and starts running *itself* — this converts your "S3 only" cloud line into real JD currency.

## Step 1 — Dockerize (~60 min)
`Dockerfile`: python base → install uv → copy project → `uv sync` → `CMD uvicorn api:app --host 0.0.0.0`. Build and run *locally* first (`docker build -t screener . && docker run -p 8000:8000 screener`). Concept: image = frozen environment (your K8s pods at work run exactly these).

## Step 2 — data to S3 (~60 min)
Create bucket + IAM user whose policy allows *only* that bucket (concept: least privilege — interview question in itself). `uv add s3fs`, then the magic: pandas/pyarrow read `s3://bucket/prices/` paths directly. Make the data root an env var (`DATA_ROOT`), local path by default, S3 in cloud.

## Step 3 — EC2 (~90 min)
Free-tier instance → install docker → run your container → security group opens port 8000 → hit `/docs` from your phone. That moment = "cloud experience" honestly on the resume. (Skip ECS/K8s — you *support* K8s at work; EC2+docker demonstrates the primitive underneath.)

## Step 4 — nightly ingest (~30 min)
Cron on the instance: `0 22 * * 1-5` run ingest. **Note what just happened:** your tmp-swap idempotent write went from "deferred nicety" to *mandatory* — unattended re-runs are exactly what it protects. Say that in interviews.

## Step 5 — monitoring (~90 min)
Add `GET /health` returning `{data_version, days_stale, universe_coverage}`; add `uv add prometheus-fastapi-instrumentator` for request metrics at `/metrics`. Freshness rule: `days_stale > 1 trading day = red`. Optional: local Grafana scraping it — you configure Grafana at work, so this is a 20-min flex. **Done when:** you can answer "how do you *know* your nightly ingest worked?" with a URL instead of "I'd check manually."

---

> **Punchline: M3 makes screens data, M4 makes correctness automatic, M5 makes operation automatic — script → framework → product, and every step is an interview sentence.**

Go do step 3+4 now (JSON + API); the `/docs` moment is a good one to end the session on. Report the screen's hit count over HTTP.
~~~