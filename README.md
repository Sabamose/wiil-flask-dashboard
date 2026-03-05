# /flask-dashboard

Claude Code skill that converts a Streamlit dashboard into a **production Flask + Tailwind CSS + ApexCharts web app** with login.

## What it does

- Reads a Streamlit dashboard and converts every component to its Flask equivalent
- Generates a complete Flask app with login authentication, sidebar navigation, and polished UI
- All charts use ApexCharts (JavaScript) — no Python charting dependencies in production
- All styling uses Tailwind CSS CDN — no build step needed
- Output is a standalone web app ready to deploy anywhere

## Usage

```
/flask-dashboard app.py --user demo --password sumapaz2025
```

### Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| First positional | Streamlit file to convert | auto-detect `*.py` with streamlit imports |
| `--user` | Login username | `admin` |
| `--password` | Login password | `admin123` |

## Conversion map

| Streamlit | Flask equivalent |
|-----------|-----------------|
| `st.metric()` | KPI card with icon + value + badge |
| `st.line_chart()` | ApexCharts area/line |
| `st.bar_chart()` | ApexCharts bar |
| `st.plotly_chart(px.pie())` | ApexCharts donut |
| `st.dataframe()` | Paginated HTML table with search |
| `st.selectbox()` | `<select>` + JS filter |
| `st.sidebar` | Fixed sidebar navigation |
| `st.columns()` | Tailwind grid |
| `st.tabs()` | Tab buttons + JS panels |

## Output

```
app.py                     # Flask backend + routes + login + data
requirements.txt           # flask, gunicorn
static/css/style.css       # Custom styles
templates/
  base.html                # Sidebar + topbar layout
  login.html               # Professional login page
  dashboard.html           # Main page with KPIs + charts
  [extra pages].html       # One per section
```

## Pipeline

This is step 3 of the Wiil dashboard pipeline:

```
/streamlit-dashboard  →  /connect-agent  →  /flask-dashboard
     SELL                   BUILD               SHIP
```

## Installation

Copy `.claude/commands/flask-dashboard.md` into your project's `.claude/commands/` directory.

## Part of

[Wiil](https://github.com/Sabamose/wiil-3) — SaaS platform for property, hotel, and restaurant management