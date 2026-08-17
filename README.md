# Composio Take-Home Starter

This repo is a submission scaffold for the AI Product Ops Intern take-home. It gives you:

- the full 100-app inventory
- a first-pass research agent script
- a verification sample generator
- a single-page HTML renderer for the final case study

## What this is

The assignment is not just "make a table." The strongest submission shows four things clearly:

1. the findings
2. the patterns across the 100 apps
3. the agent or pipeline that did the work
4. the verification loop that improved accuracy

This scaffold is built around that structure.

## Project layout

```text
data/
  apps.json
  research_results.sample.json
scripts/
  research_apps.py
  verify_sample.py
  render_case_study.py
dist/
  index.html
```

## How to run

1. Create a virtual environment and install dependencies.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Set your Gemini API key.

```powershell
$env:GEMINI_API_KEY="your_key_here"
$env:GEMINI_MODEL="gemini-2.5-pro"
```

3. Run the first-pass research agent.

```powershell
python scripts/research_apps.py
```

4. Generate a human-review sample.

```powershell
python scripts/verify_sample.py
```

5. Render the single-page HTML case study.

```powershell
python scripts/render_case_study.py
```

Open `dist/index.html` in a browser and deploy that file anywhere static.

## Recommended workflow

1. Run a first pass across all 100 apps using the official seed URLs.
2. Review obvious failures where the seed URL is a generic homepage rather than a docs page.
3. For weak rows, add better developer-doc URLs into `data/apps.json`.
4. Re-run the agent for the failed subset.
5. Run `verify_sample.py`, then manually review 10 to 12 apps against official docs.
6. Record misses honestly.
7. Update the final narrative with real patterns:
   - dominant auth methods
   - categories with the most self-serve APIs
   - categories most often blocked by admin approval or partnerships
   - where MCP already exists
   - where outreach is required

## What to say in the case study

Use the page to make the reviewer's job easy:

- Top: 3 sharp findings in plain English.
- Middle: your agent workflow and where a human stepped in.
- Proof: link to the repo and the rendered page.
- Verification: a small sample with "right / wrong / fixed" outcomes.
- Bottom: the full matrix.

## Important limitations

- This starter uses one official seed URL per app. Some of those are product homepages, not docs.
- That is intentional for speed, but you should upgrade weak seeds before final submission.
- The first-pass output should not be presented as final truth without verification.
- Your strongest signal is not raw automation volume. It is whether you show accurate corrections and pattern recognition.

## Suggested improvements before submitting

- Add a second source fetch step for known docs subpages such as auth or API overview.
- Cache fetched pages locally to make reruns cheaper and auditable.
- Add a retry queue for low-confidence rows only.
- Replace the placeholder headline findings with measured insights from your actual output.
