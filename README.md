# Cricket Player Stats Analyst

Mini-project AI-29. A Streamlit app where a fan or analyst uploads a player statistics CSV, asks questions in plain English, and gets stat-backed answers, leaderboards, player comparisons and a short match-preview note.

## Problem and Dataset Source

**Problem.** Cricket statistics tables are hard to query without writing code. This app lets a user ask a question in plain English and see the answer as a table, while making sure every number comes from the uploaded file and not from the AI's memory.

**Dataset.** `data/player_stats.csv` is synthetic. It is created by `generate_data.py` with a fixed random seed (42): 135 rows, 57 invented players, 6 invented teams, formats T20 / ODI / Test. No real cricketers or real statistics are used.

Columns: `player, team, format, matches, runs, strike_rate, wickets, economy` (one row = one player in one format).

Computed in code:

- `runs_per_match = runs / matches` (a batting average proxy, because the file has no dismissals column)
- `wickets_per_match = wickets / matches`

Ranking rules (minimum 5 matches in the format):

- Batting: highest runs per match, tie broken by higher strike rate.
- Bowling: players with at least 1 wicket, highest wickets per match, tie broken by lower economy.

## AI Workflow and Prompts

1. **Question to filter.** The app sends the model only the question, the column names and the allowed format values. The model returns a JSON filter. Python validates the JSON, applies it with pandas, and shows the filter and the result table.
2. **Player comparison.** Python sends only the two selected players' rows and computed metrics. The model writes a short comparison.
3. **Match-preview note.** Python sends only team facts computed with pandas. The model writes a note of at most 150 words; Python checks the word count.
4. **Grounding check.** After each written reply, Python pulls every number out of the AI text and checks it against the numbers that were sent. Any number not found is shown in a warning.

All prompts are in `prompts/prompts.md` and as constants at the top of `app.py` (`FILTER_PROMPT`, `COMPARE_PROMPT`, `PREVIEW_PROMPT`).

## Model Used

`openai/gpt-oss-20b` via the Groq API.

## Test Results

See `test-log.md` (12 tests: 5 normal, 3 edge cases, 2 invalid inputs, 1 altered-numbers test, 1 re-test).

_To fill in after running the tests: how many passed, how many failed, and what failed._

## Improvement and Re-test

`FILTER_PROMPT` was changed from version 1 to version 2 (both are in `prompts/prompts.md`). Version 2 defines "best bowler", "best batter" and "most economical", and always removes players with 0 wickets from bowling questions.

_To fill in after running tests 3 and 12: what the filter looked like before and after the change._

## Responsible AI Checks

- Every statistic, filter, ranking, count and total is computed in pandas. The AI never calculates or ranks.
- The filter step never sends data rows to the model.
- The comparison and preview prompts tell the model to use only the numbers provided, to write "not available in the uploaded file" for anything missing, and to make no personal remarks about players.
- A question about a player who is not in the file gets "Player not found in the uploaded file", never an AI guess.
- A grounding check flags any number in the AI text that was not in the data sent.
- The label "Data as per uploaded file" is shown under tables, charts and AI output.
- The API key is read from Streamlit secrets or an environment variable and is never in the code.
- Synthetic data only. Review all AI output before use.

## Live App Link

_Add the Streamlit Community Cloud link here after deploying._

## How to run locally

1. `pip install -r requirements.txt`
2. `python generate_data.py` (creates `data/player_stats.csv`; a copy is already included)
3. Create the file `.streamlit/secrets.toml` with one line: `GROQ_API_KEY = "your_groq_api_key_here"`
4. `streamlit run app.py`
5. Tick "Use sample data" or upload your own CSV.

## How to deploy on Streamlit Community Cloud

1. Push this folder to a GitHub repository (`.gitignore` keeps `.streamlit/secrets.toml` and `.env` out).
2. Go to share.streamlit.io, choose "Create app", pick the repository and set the main file to `app.py`.
3. Open Advanced settings, then Secrets, and paste: `GROQ_API_KEY = "your_real_key"`
4. Deploy, then copy the app link into the "Live App Link" section above.
