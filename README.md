# Spotify Personal Dashboard

An interactive dashboard analyzing my personal Spotify listening data, enriched with AI-generated insights from large language models.

## What it does

This app pulls data from the Spotify Web API (top tracks, top artists, recently played, audio features), stores it locally in SQLite, and visualizes my listening patterns through an interactive Streamlit dashboard. It also features an **AI Insights** section where Claude analyzes the data and surfaces patterns and recommendations a human might miss.

## Tech stack

- Python 3.12 with [uv](https://github.com/astral-sh/uv)
- Spotipy for Spotify Web API
- SQLite for local persistence
- Pandas for data wrangling
- Streamlit + Plotly for visualization
- Anthropic Claude API for AI insights

## Setup

\`\`\`bash
git clone https://github.com/<your-username>/spotify-personal-dashboard.git
cd spotify-personal-dashboard
uv sync
cp .env.example .env
# Edit .env with your Spotify credentials
uv run streamlit run app.py
\`\`\`

## Credentials needed

- Spotify app from [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard), redirect URI: \`http://127.0.0.1:8888/callback\`
- (Optional) Anthropic API key from [console.anthropic.com](https://console.anthropic.com)

## License

MIT
