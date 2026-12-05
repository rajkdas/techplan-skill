# gtdskill

**A self-contained agent skill that gathers Google search trend data.**
It shows plain-English progress while it works. It keeps every data point.

![License](https://img.shields.io/badge/license-MIT-green)
![Node](https://img.shields.io/badge/node-%3E%3D20-blue)
![Dependencies](https://img.shields.io/badge/runtime%20deps-2-lightgrey)

---

## What it is

`gtdskill` collects search trend data for a keyword. It returns clean JSON.
It works as a CLI tool and as an agent skill.

Use it to answer questions such as:

- How does interest in a term change over time?
- Which regions search for a term the most?
- Which related queries are rising?
- What is trending right now in a country?
- About how many searches per day does a term get?

## Why this skill

| Property | Behaviour |
|---|---|
| Self-contained | All data-layer code lives in this repository. |
| Small | Two runtime dependencies: `undici` and `tough-cookie`. |
| Transparent | It prints what it is doing, in plain English. |
| Complete | It keeps every data point. It drops nothing. |
| Local | It installs into a local folder. It changes nothing global. |
| Honest | It labels volume numbers as estimates, not measured counts. |

It does **not** use a crawling framework. It does **not** use a headless browser.
Google Trends serves JSON over HTTPS, so a focused HTTP client is enough.

---

## What it does in the background

When you run a command, the skill:

1. Reads your request: action, keyword, region, and time range.
2. Warms a session cookie from a Google Trends entry page.
3. Requests an explore token for your keyword.
4. Fetches the widget data over plain HTTPS.
5. Prints progress text every few seconds while it waits.
6. Parses the response and keeps all data points.
7. Prints clean JSON.

Progress text goes to **stderr**. JSON data goes to **stdout**. The two never mix.

### How it stays reliable

- A cookie jar holds the session cookie and refreshes it when needed.
- Requests are spaced about one second apart.
- HTTP 429 honours `Retry-After` with a bounded backoff.
- CAPTCHA and "unusual traffic" pages are detected and reported, not hammered.
- `HTTPS_PROXY` or `HTTP_PROXY` routes traffic through a proxy when an IP is blocked.

---

## Requirements

- Node.js **20** or later.
- Windows, macOS, or Linux.

## Install

```bash
git clone https://github.com/USERNAME/gtdskill.git
cd gtdskill
npm install
```

Replace `USERNAME` with your account name.

`npm install` creates a local `node_modules` folder. It installs nothing globally.
This is the same idea as a Python `venv`.

## Quick start

```bash
node gtdskill.js doctor
node gtdskill.js all "AI tools" --geo US --time "today 12-m"
```

Run `doctor` first. It tests the connection.

---

## Actions

| Action | What it returns |
|---|---|
| `time` | Full interest-over-time series and averages. |
| `region` | Interest by region at the requested resolution. |
| `related` | Related queries and related topics, top and rising. |
| `suggest` | Autocomplete suggestions. |
| `compare` | Two to five keywords on one shared scale. |
| `now` | Trending searches for a country. |
| `snapshot` | Calibrated daily volume, plus series and related data. |
| `all` | Every data type for one keyword in one call. |
| `doctor` | A connection test. |
| `help` | Usage text. |

Use `all` when you want complete data.

## Usage

```bash
node gtdskill.js <action> [keyword] [flags]
```

## Flags

| Flag | Default | Meaning |
|---|---|---|
| `--geo` | `US` | Country code. Use an empty value for worldwide. |
| `--time` | `today 12-m` | Time range. See the valid values below. |
| `--resolution` | `REGION` | `COUNTRY`, `REGION`, `CITY`, or `DMA`. `DMA` needs a US geo. |
| `--hours` | `24` | Trending window: `4`, `24`, `48`, or `168`. |
| `--lang` | `en-US` | Locale. |
| `--type` | `web` | `web`, `images`, `news`, `youtube`, or `shopping`. |
| `--category` | `0` | Category id. `0` means all categories. |
| `--timeout` | `30000` | Per-request timeout in milliseconds. |
| `--max-retries` | `1` | Bounded retries. Accepts `0` to `4`. |
| `--anchors` | none | Path to an anchor override file. |

Both `--flag value` and `--flag=value` work.

## Valid time ranges

```
now 1-H
now 4-H
now 1-d
now 7-d
today 1-m
today 3-m
today 12-m
today 5-y
all
```

Use `today 12-m` for twelve months. The value `now 12-m` is not valid.

---

## Examples

```bash
# Everything for one keyword
node gtdskill.js all "AI tools" --geo US --time "today 12-m"

# Interest over time
node gtdskill.js time "chatgpt" --geo US --time "now 7-d"

# Interest by city
node gtdskill.js region "chatgpt" --geo US --resolution CITY

# Related queries and topics
node gtdskill.js related "chatgpt"

# Autocomplete suggestions
node gtdskill.js suggest "chat"

# Compare keywords on one scale
node gtdskill.js compare "chatgpt,gemini,copilot" --time "today 3-m"

# Trending now
node gtdskill.js now --geo US --hours 24

# Estimated daily volume
node gtdskill.js snapshot "chatgpt"

# Use a proxy
HTTPS_PROXY=http://127.0.0.1:8080 node gtdskill.js doctor
```

On Windows PowerShell, set the proxy first:

```powershell
$env:HTTPS_PROXY = "http://127.0.0.1:8080"
node gtdskill.js doctor
```

---

## Output

### Progress (stderr)

The skill tells you what it is doing:

```
[gtdskill] I am gtdskill. I get search trend data for you.
[gtdskill] Request: action=all, keyword="AI tools", geo=US, time=today 12-m.
[gtdskill] Warming up the session cookie.
[gtdskill] Requesting the explore token.
[gtdskill] Fetching multiline data.
[gtdskill] Still working on region data. Seconds passed: 3.
[gtdskill] Done. I found data for your request.
```

### Data (stdout)

Success:

```json
{
  "ok": true,
  "skill": "gtdskill",
  "action": "time",
  "input": { "keyword": "chatgpt", "geo": "US", "time": "today 12-m" },
  "data": { },
  "meta": { "upstreamRequests": 3, "durationMs": 4120 }
}
```

Failure:

```json
{
  "ok": false,
  "skill": "gtdskill",
  "action": "time",
  "error": { "code": "RATE_LIMITED", "message": "Rate limited. Wait 8s.", "retryAfterSec": 8 }
}
```

Save the data and keep the progress separate:

```bash
node gtdskill.js all "AI tools" > data.json
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success. An empty but valid result also returns `0`. |
| `1` | General failure. |
| `2` | Partial success. |
| `3` | Blocked or rate limited. |
| `4` | Invalid input. |

---

## Data retention policy

This skill keeps every data point. This rule has no exceptions.

1. It keeps every timeline point, including partial points and zeros.
2. It keeps every region row, including rows with no data.
3. It keeps both `top` and `rising` lists.
4. It keeps `value`, `formattedValue`, and `hasData` for every array.
5. It keeps all trending rows.
6. It never truncates a series to a preview.
7. It never replaces raw data with a summary.

Each point carries a `hasData` flag. Use that flag to judge quality.
Do not assume a zero means a real drop.

---

## Search volume calibration

Google Trends returns relative interest on a 0 to 100 scale. It does not return
absolute counts. The skill estimates volume with an anchor term.

It puts your term and one anchor in a single comparison. This gives one shared scale.

```
anchorLevel = mean of the anchor points that have data
traffic     = round(termValue / anchorLevel * dailySearches)
```

The skill returns `null` for traffic unless all three conditions are true:

1. At least one anchor point has data.
2. `anchorLevel` is `1` or more.
3. At least 25 percent of those anchor points are above zero.

The relative series stays valid even when traffic is `null`.

> **These numbers are estimates.** They come from an anchor baseline.
> They are not measured Google counts. Treat them as a range, not a fact.

### Built-in anchors

| Region | Anchor term | Searches per day |
|---|---|---|
| US | sudoku | 88,000 |
| CA | sudoku | 15,000 |
| GB | crossword solver | 27,000 |
| DE | Kreuzworträtsel | 22,000 |
| FR | sudoku | 22,000 |
| JP | テトリス | 18,000 |
| Worldwide | stopwatch | 160,000 |

Tolerance is ±50 percent. A region never inherits another region's volume.
Calibration applies to web search in category `0` only.

### Override the anchors

Copy the example file and edit it:

```bash
cp anchors.example.json anchors.override.json
```

The skill loads overrides in this order:

1. `lib/anchors.json` — built-in defaults.
2. `anchors.override.json` in the working directory.
3. The file given by `--anchors`.

Later sources win. The skill tells you when an override file loads.

```bash
node gtdskill.js snapshot "chatgpt" --anchors ./my-anchors.json
```

---

## Troubleshooting

| Symptom | Cause | What to do |
|---|---|---|
| `RATE_LIMITED` | Google returned HTTP 429. | Wait for `retryAfterSec`. Then retry. Or set a proxy. |
| `BLOCKED` | Google returned a challenge page. | Stop. Retry later. Lower the request rate. Or set a proxy. |
| `NETWORK_ERROR` | The connection failed. | Check the network, DNS, or firewall. Set a proxy if needed. |
| `TRENDS_TIMEOUT` | A request took too long. | Raise `--timeout`. The maximum useful value is `60000`. |
| `TRENDS_PROTOCOL_CHANGED` | The public endpoint changed. | Retry later. Then check for an update. |
| Sparse or empty series | The keyword has very low volume. | Use a broader keyword. Use a longer range, such as `today 12-m`. |
| `traffic` is `null` | The anchor failed its gate. | Use the relative series. Or override the anchor. |

An anchor term such as `sudoku` is a baseline for the estimate.
It is not your keyword.

---

## Use as an agent skill

Copy this folder into the skills directory of your agent:

```
.claude/skills/gtdskill/
.agents/skills/gtdskill/
```

Then run `npm install` inside that folder one time.

The agent reads `SKILL.md`. It runs the CLI. It parses the JSON on stdout.
See `reference.md` for the full flag list.

---

## Project layout

```
gtdskill/
  gtdskill.js            CLI entry, progress reporter, action dispatch
  lib/
    gtd-core.js          data layer: transport, session, limiter, retry, client, parsers, calibration
    anchors.json         built-in calibration baselines
  test/
    fixtures/            saved responses for offline tests
  SKILL.md               skill definition
  reference.md           full flag and action reference
  examples/queries.md
  anchors.example.json
  README.md
  CHANGELOG.md
  LICENSE
```

## Tests

The tests use saved fixtures. They do not call Google.

```bash
npm test
```

For a live check, run:

```bash
node gtdskill.js doctor
```

---

## Design rules

These rules keep the project small and independent.

1. All data-layer code is original and lives in this repository.
2. Only two runtime dependencies are allowed: `undici` and `tough-cookie`.
3. No crawling framework. No headless browser. No agent platform SDK.
4. No reference project is installed, imported, aliased, or called.
5. Every data point is kept.
6. Progress is never silent.
7. Dependencies install locally only.

## Scope and limits

- This project uses undocumented public endpoints. They can change without notice.
- Use it for light, interactive analysis. Do not use it for bulk scraping.
- It is not affiliated with or endorsed by Google.
- Respect the terms of service of the services you query.

---

## Credits

This is a new, self-contained project. It does not install or call either
reference repository. It was inspired by:

- Skill structure — https://github.com/terryds/google-trends-skill
- Data-layer approach — https://github.com/meka-im/google-trends-for-agent

Thank you to the authors of both projects for publishing their work.

## License

MIT. See [LICENSE](LICENSE).