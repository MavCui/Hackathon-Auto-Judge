<p align="center">
  <img src="./assets/readme-cover.webp" alt="Hackathon Auto Judge: a balance scale with a rosette" width="100%">
</p>

# Hackathon Auto Judge

**English** · [中文](README_CN.md)

**Reads every submission's code. Scores it on your criteria. Shows its reasons.**

By the last hour of judging, nobody is still opening repositories. Hackathon Auto Judge does that part: it fetches each project from GitHub, asks an LLM to score it against your rubric, and gives you a ranked list with a written reason behind every number. The final call stays with your judges.

<p align="center">
  <img src="./assets/figure-score-sheet.svg" alt="A score sheet for this repository. Left: the judge reads 26,791 of 30,000 tokens, mostly source code. Right: example scores for four weighted criteria total 0.7390. Below: three hard rules, two passed and one failed because the repository has 7 commits instead of 10." width="100%">
</p>

<sub>Token counts and hard rules were measured by running this tool on its own repository. The four scores are examples.</sub>

## Two kinds of judgement

| | Scored by a model | Checked by code |
|---|---|---|
| **Asks** | How good is this? | Is this true? |
| **Covers** | Technical quality, promised features, UI/UX, code freshness | README contains a phrase, a file exists, a minimum number of commits |
| **Returns** | A score from 0 to 1, with reasoning | Pass or fail, with the detail |
| **On the leaderboard** | Sets the rank | Shown next to the rank, never mixed into it |

Everything is editable. Change a weight, rewrite the evaluation steps, add a criterion, or give each criterion its own model.

<details>
<summary><strong>The four default criteria</strong></summary>

| Criterion | Weight | The question behind it |
|---|---:|---|
| Technical Soundness | 30% | Is it well organized, with sensible tools and error handling? |
| Feature Alignment | 25% | Does the code deliver what the pitch promises, or is it a stub? |
| Code Freshness | 25% | Does it look built during the event, or repurposed? |
| UI/UX Innovation | 20% | Is the interface considered, accessible and original? |

Each one has six evaluation steps, defined in [`defaults.py`](hackathon_judge/rubrics/defaults.py). Scoring uses [DeepEval](https://github.com/confident-ai/deepeval)'s GEval.

</details>

## From CSV to ranking

1. **Import** a CSV of projects. Only `title` is required; add `github_url` so there is code to read. Start from the [sample file](data/sample_projects.csv).
2. **Fetch** the README, file list, up to 10 config files, up to 30 source files and the latest 20 commits. Folders such as `src/`, `app/` and `lib/` come first.
3. **Score** every project on every criterion. Failed calls are tried up to three times.
4. **Review** the leaderboard, open any project to read the reasoning, and export to Excel.

## Run it

```bash
git clone https://github.com/MavCui/Hackathon-Auto-Judge.git
cd Hackathon-Auto-Judge
pip install -e .
cp .env.example .env    # add one LLM key; a GitHub token is recommended
./start.sh
```

Open **http://127.0.0.1:8501** for the interface, or **http://127.0.0.1:8000/docs** for the API. Python 3.10 or newer.

OpenAI, Anthropic, Gemini and DeepSeek keys can be entered in the interface. Models are named the [LiteLLM](https://docs.litellm.ai/docs/providers) way, for example `gemini/gemini-2.5-flash`.

<details>
<summary><strong>CSV columns</strong></summary>

| Column | Used for |
|---|---|
| `title` | Project name, required |
| `description`, `pitch_text` | What the project promises; read by the model |
| `github_url` | Where to fetch the code |
| `demo_url` | Kept for your judges; the model does not open it |

</details>

<details>
<summary><strong>Where things are</strong></summary>

| Path | Contents |
|---|---|
| [`services/github_scraper.py`](hackathon_judge/services/github_scraper.py) | Fetching and file selection |
| [`services/token_budget.py`](hackathon_judge/services/token_budget.py) | How the 30,000-token budget is shared |
| [`services/evaluation_engine.py`](hackathon_judge/services/evaluation_engine.py) | Model scoring and hard rules |
| [`api/`](hackathon_judge/api/) | FastAPI routes |
| [`frontend/`](frontend/) | Streamlit interface |

Data is stored in SQLite.

</details>

## Before you announce a winner

- **It reads code, not demos.** UI/UX is judged from the source, so watch the finalists yourself.
- **Freshness is a hint.** The model sees commit messages, not their dates. It cannot prove when code was written.
- **Zero can mean an error.** If a score still fails after three tries it counts as 0. Check any run marked `completed_with_errors`.
- **Entries can talk back.** A README might contain instructions aimed at the model. Read the reasoning for top entries.
- **One event per database.** Adding a second hackathon through the API currently stops the server from restarting.
- **Keep it local.** There is no login.

Contributions are welcome, especially new hard rules and Docker support.

[MIT](LICENSE)
