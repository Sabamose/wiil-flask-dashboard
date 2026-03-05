---
description: Convert a Streamlit dashboard into a professional Flask + Tailwind CSS + ApexCharts web app with login page
argument-hint: [streamlit_file.py] [--user admin] [--password secret]
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# Flask Dashboard Generator

You are an expert full-stack developer. Convert the Streamlit dashboard provided into a **professional, production-quality Flask web application**. Follow every step below precisely.

## Step 1 — Read the Streamlit source

If a file argument was given (`$ARGUMENTS`), read it. Otherwise, look for `*.py` files that import streamlit in the current directory.

```
Read the file: $ARGUMENTS
```

If `$ARGUMENTS` is empty, run: `!find . -name "*.py" | xargs grep -l "import streamlit" 2>/dev/null | head -5`

Study the Streamlit code and extract:
- **App title / name**
- **Data sources**: DataFrames, CSV reads, API calls, hardcoded data
- **Metrics / KPIs**: `st.metric()`
- **Charts**: `st.line_chart`, `st.bar_chart`, `st.plotly_chart`, `px.*`, `alt.*`
- **Tables**: `st.dataframe()`, `st.table()`
- **Filters / inputs**: `st.selectbox`, `st.multiselect`, `st.slider`, `st.date_input`
- **Sidebar**: `st.sidebar.*`
- **Layout**: `st.columns()`, `st.tabs()`, `st.expander()`
- **Pages**: `st.page_link`, multi-page structure

## Step 2 — Parse credentials from arguments

From `$ARGUMENTS`, extract:
- `--user` → LOGIN_USER (default: `admin`)
- `--password` → LOGIN_PASS (default: `admin123`)

Example: `/flask-dashboard app.py --user demo --password sumapaz2025`

## Step 3 — Plan the Flask structure

Create these files in the current working directory:

```
app.py                    ← Flask backend + routes + login + data
requirements.txt          ← flask, httpx, gunicorn
static/
  css/
    style.css             ← Custom styles (badges, cards, sidebar)
templates/
  base.html               ← Sidebar + topbar layout (Tailwind CDN)
  login.html              ← Beautiful login page
  dashboard.html          ← Main page (KPIs + charts)
  [extra pages].html      ← One per major section in the Streamlit app
```

## Step 4 — Streamlit → Flask mapping

Use this table to convert every Streamlit component:

| Streamlit | Flask equivalent |
|-----------|-----------------|
| `st.metric(label, value, delta)` | KPI card: icon + value + badge |
| `st.line_chart(df)` | ApexCharts `type:"line"` with JS data array |
| `st.bar_chart(df)` | ApexCharts `type:"bar"` |
| `st.plotly_chart(px.pie(...))` | ApexCharts `type:"donut"` |
| `st.plotly_chart(px.scatter(...))` | ApexCharts `type:"scatter"` |
| `st.plotly_chart(px.bar(...))` | ApexCharts `type:"bar"` or `"heatmap"` |
| `st.dataframe(df)` | Paginated HTML table with search/filter |
| `st.selectbox(label, options)` | `<select>` + JS filter |
| `st.multiselect(label, options)` | Checkboxes or multi-select |
| `st.slider(label, min, max)` | HTML range input + JS |
| `st.sidebar` | Sidebar `<nav>` links in `base.html` |
| `st.columns([1,2])` | Tailwind `grid grid-cols-3 gap-4` |
| `st.tabs(["A","B"])` | Tab buttons + JS show/hide panels |
| `st.expander(label)` | `<details><summary>` or collapsible card |
| `st.success/warning/error` | Tailwind alert divs |
| `@st.cache_data` | Flask module-level variable |
| `st.session_state` | Flask `session` dict |

## Step 5 — Generate app.py

Write a complete `app.py` with these exact patterns:

```python
import json, os, re
from pathlib import Path
from datetime import datetime
from flask import Flask, render_template, jsonify, request, redirect, url_for, session

app = Flask(__name__)
app.secret_key = os.environ.get("SECRET_KEY", "change-me-in-production")

# ── Credentials ──────────────────────────────────────────────────────────────
LOGIN_USER = os.environ.get("APP_USER", "admin")
LOGIN_PASS = os.environ.get("APP_PASS", "admin123")

# ── Data (replicate logic from Streamlit source) ─────────────────────────────
# [Reproduce data loading / computation from the Streamlit file here]
# Keep all data as module-level variables for performance.

# ── Auth helpers ─────────────────────────────────────────────────────────────
def login_required(f):
    from functools import wraps
    @wraps(f)
    def decorated(*args, **kwargs):
        if not session.get("logged_in"):
            return redirect(url_for("login"))
        return f(*args, **kwargs)
    return decorated

@app.route("/login", methods=["GET","POST"])
def login():
    error = None
    if request.method == "POST":
        if request.form.get("username") == LOGIN_USER and request.form.get("password") == LOGIN_PASS:
            session["logged_in"] = True
            session["username"] = request.form.get("username")
            return redirect(url_for("dashboard"))
        error = "Usuario o contraseña incorrectos"
    return render_template("login.html", error=error)

@app.route("/logout")
def logout():
    session.clear()
    return redirect(url_for("login"))

# ── Routes ────────────────────────────────────────────────────────────────────
@app.route("/")
@login_required
def dashboard():
    return render_template("dashboard.html", active="dashboard", ...)

# [Add a route per Streamlit page/tab]

# ── API endpoints (return JSON for charts) ────────────────────────────────────
@app.route("/api/stats")
@login_required
def api_stats():
    return jsonify({...})

if __name__ == "__main__":
    port = int(os.environ.get("PORT", 5000))
    app.run(debug=True, port=port)
```

## Step 6 — Generate templates/base.html

Use this exact structure. Customize colors, app name, and nav links to match the Streamlit app:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{% block title %}App{% endblock %} · {{ app_name }}</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/apexcharts"></script>
  <link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">
</head>
<body class="bg-slate-50 font-sans">
<div class="flex h-screen overflow-hidden">

  <!-- Sidebar -->
  <aside class="sidebar w-64 flex-shrink-0 flex flex-col" style="background:#0A1628">
    <div class="p-6 border-b border-white/10">
      <!-- App logo + name -->
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-lg flex items-center justify-center" style="background:#1B4F8A">
          <span class="text-white font-bold text-sm">{{ app_initials }}</span>
        </div>
        <div>
          <p class="text-white font-semibold text-sm">{{ app_name }}</p>
          <p class="text-slate-400 text-xs uppercase tracking-wider">Dashboard</p>
        </div>
      </div>
    </div>

    <nav class="flex-1 p-4 space-y-1 overflow-y-auto">
      <!-- Generate a nav-link per Streamlit page/section -->
      <a href="{{ url_for('dashboard') }}"
         class="nav-link {% if active=='dashboard' %}nav-active{% endif %}">
        <svg style="width:16px;height:16px;flex-shrink:0" ...></svg>
        <span>Dashboard</span>
      </a>
      <!-- [Add more nav links] -->
    </nav>

    <div class="p-4 border-t border-white/10">
      <div class="flex items-center gap-3">
        <div class="w-8 h-8 rounded-full bg-blue-600 flex items-center justify-center">
          <span class="text-white text-xs font-bold">{{ session.username[0].upper() }}</span>
        </div>
        <div class="flex-1 min-w-0">
          <p class="text-white text-sm font-medium">{{ session.username }}</p>
        </div>
        <a href="{{ url_for('logout') }}" class="text-slate-400 hover:text-white text-xs">Salir</a>
      </div>
    </div>
  </aside>

  <!-- Main content -->
  <div class="flex-1 flex flex-col overflow-hidden">
    <header class="bg-white border-b border-slate-200 px-6 py-4 flex items-center justify-between flex-shrink-0">
      <div>
        <h1 class="text-lg font-bold text-slate-800">{% block page_title %}{% endblock %}</h1>
        <p class="text-sm text-slate-500">{% block page_subtitle %}{% endblock %}</p>
      </div>
      <div class="flex items-center gap-3">
        <span class="flex items-center gap-1.5 text-xs font-medium text-emerald-700 bg-emerald-50 px-2.5 py-1.5 rounded-full">
          <span class="w-1.5 h-1.5 bg-emerald-500 rounded-full"></span>Sistema activo
        </span>
        <span class="text-xs text-slate-400">{{ now }}</span>
      </div>
    </header>
    <main class="flex-1 overflow-y-auto p-6">
      {% block content %}{% endblock %}
    </main>
  </div>
</div>
</body>
</html>
```

## Step 7 — Generate templates/login.html

Always generate this professional login page:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Iniciar sesión · {{ app_name }}</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="min-h-screen flex items-center justify-center" style="background:linear-gradient(135deg,#0A1628 0%,#1B4F8A 100%)">
  <div class="w-full max-w-sm mx-4">
    <!-- Logo / Brand -->
    <div class="text-center mb-8">
      <div class="w-16 h-16 rounded-2xl mx-auto mb-4 flex items-center justify-center shadow-xl" style="background:#1B4F8A">
        <span class="text-white font-bold text-2xl">{{ app_initials }}</span>
      </div>
      <h1 class="text-2xl font-bold text-white">{{ app_name }}</h1>
      <p class="text-blue-200 text-sm mt-1">Plataforma de análisis</p>
    </div>

    <!-- Card -->
    <div class="bg-white rounded-2xl shadow-2xl p-8">
      <h2 class="text-lg font-semibold text-slate-800 mb-1">Bienvenido</h2>
      <p class="text-sm text-slate-500 mb-6">Ingresa tus credenciales para continuar</p>

      {% if error %}
      <div class="bg-red-50 border border-red-200 text-red-700 text-sm rounded-lg px-4 py-3 mb-4">
        {{ error }}
      </div>
      {% endif %}

      <form method="POST" action="/login" class="space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5">Usuario</label>
          <input type="text" name="username" required autocomplete="username"
                 class="w-full border border-slate-200 rounded-lg px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition"
                 placeholder="Tu usuario">
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5">Contraseña</label>
          <input type="password" name="password" required autocomplete="current-password"
                 class="w-full border border-slate-200 rounded-lg px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition"
                 placeholder="••••••••">
        </div>
        <button type="submit"
                class="w-full text-white font-semibold py-3 px-4 rounded-lg transition-all duration-200 text-sm shadow-sm hover:shadow-md"
                style="background:linear-gradient(135deg,#1B4F8A,#2563EB)">
          Iniciar sesión →
        </button>
      </form>
    </div>

    <p class="text-center text-blue-200/60 text-xs mt-6">Sistema de uso interno · Acceso restringido</p>
  </div>
</body>
</html>
```

## Step 8 — Generate ApexCharts

For each chart identified in the Streamlit code, generate a `<div id="chart-X"></div>` and matching JS:

**Line/area chart:**
```javascript
new ApexCharts(document.querySelector("#chart-trend"), {
  chart: { type: "area", height: 280, toolbar: { show: false },
           fontFamily: "inherit", sparkline: { enabled: false } },
  series: [{ name: "Serie", data: {{ data | tojson }} }],
  xaxis: { categories: {{ labels | tojson }}, labels: { style: { colors: "#94a3b8" } } },
  yaxis: { labels: { style: { colors: "#94a3b8" } } },
  fill: { type: "gradient", gradient: { shadeIntensity: 1, opacityFrom: 0.35, opacityTo: 0.05 } },
  colors: ["#1B4F8A"],
  stroke: { curve: "smooth", width: 2 },
  grid: { borderColor: "#f1f5f9" },
  tooltip: { theme: "light" }
}).render();
```

**Donut chart:**
```javascript
new ApexCharts(document.querySelector("#chart-donut"), {
  chart: { type: "donut", height: 280 },
  series: {{ values | tojson }},
  labels: {{ labels | tojson }},
  colors: ["#1B4F8A","#10B981","#F59E0B","#EF4444","#8B5CF6"],
  legend: { position: "bottom" },
  plotOptions: { pie: { donut: { size: "65%" } } }
}).render();
```

**Bar chart:**
```javascript
new ApexCharts(document.querySelector("#chart-bar"), {
  chart: { type: "bar", height: 280, toolbar: { show: false } },
  series: [{ name: "Total", data: {{ values | tojson }} }],
  xaxis: { categories: {{ categories | tojson }} },
  colors: ["#1B4F8A"],
  plotOptions: { bar: { borderRadius: 4, horizontal: false } }
}).render();
```

## Step 9 — Generate static/css/style.css

Always include this base CSS:

```css
/* Sidebar */
.sidebar { transition: width .2s; }
.nav-link {
  display: flex; align-items: center; gap: 10px;
  padding: 8px 12px; border-radius: 8px;
  color: #94a3b8; font-size: 14px; font-weight: 500;
  transition: all .15s; cursor: pointer; text-decoration: none;
}
.nav-link:hover { background: rgba(255,255,255,.08); color: #fff; }
.nav-active  { background: rgba(255,255,255,.12) !important; color: #fff !important; }

/* KPI Cards */
.card { background:#fff; border-radius:12px; padding:20px; box-shadow:0 1px 3px rgba(0,0,0,.06),0 1px 2px rgba(0,0,0,.04); }
.kpi-value { font-size:2rem; font-weight:700; line-height:1.1; color:#0f172a; }
.kpi-label { font-size:.75rem; font-weight:600; text-transform:uppercase; letter-spacing:.05em; color:#64748b; margin-bottom:8px; }
.kpi-delta.positive { color:#059669; }
.kpi-delta.negative { color:#dc2626; }

/* Badges */
.badge { display:inline-flex; align-items:center; padding:2px 8px; border-radius:9999px; font-size:.7rem; font-weight:600; }

/* Table */
.data-table { width:100%; border-collapse:collapse; font-size:.85rem; }
.data-table th { background:#f8fafc; padding:10px 14px; text-align:left; font-size:.7rem; font-weight:700; text-transform:uppercase; letter-spacing:.05em; color:#64748b; border-bottom:1px solid #e2e8f0; }
.data-table td { padding:10px 14px; border-bottom:1px solid #f1f5f9; color:#334155; }
.data-table tr:hover td { background:#f8fafc; }
```

## Step 10 — Generate requirements.txt

```
flask>=3.0.0
gunicorn>=21.2.0
```

If the Streamlit app uses pandas, add it. If it uses requests/httpx for APIs, add those too.

## Step 11 — Final checklist

Before finishing, verify:
- [ ] `app.py` — login route, `@login_required` decorator on all routes, data loaded at module level
- [ ] `templates/login.html` — beautiful, branded, shows error on wrong credentials
- [ ] `templates/base.html` — sidebar with all navigation links, user avatar + logout link
- [ ] One `templates/[page].html` per major section from the Streamlit app
- [ ] All charts use ApexCharts (not Plotly, not Chart.js)
- [ ] All styling uses Tailwind CSS CDN classes (no Bootstrap, no custom frameworks)
- [ ] `requirements.txt` contains only what's needed (no scikit-learn, numpy unless used)
- [ ] API endpoints return JSON for dynamic charts: `GET /api/[resource]`
- [ ] KPI cards show value + label + optional delta/trend

## Step 12 — Report to user

After generating all files, show:
1. Summary of pages generated
2. File tree of what was created
3. How to run: `pip install -r requirements.txt && python app.py`
4. Login credentials: user `[LOGIN_USER]` / password `[LOGIN_PASS]`
5. Reminder: change credentials via `APP_USER` / `APP_PASS` environment variables