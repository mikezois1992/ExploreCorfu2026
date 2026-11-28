# 🌍 Explore Corfu
**Walk the Island. Discover the Unseen.**

**Explore Corfu** is an interactive tourism and navigation web application developed with Python and Flask, designed to help visitors discover and explore the island of Corfu, Greece.

The application combines tourist information, interactive maps, GPS navigation, and automatic translation in a user-friendly environment.

## 🚀 Features

- 🗺️ Interactive destination maps using Leaflet and OpenStreetMap.
- 📍 Live GPS tracking and route planning for walking and driving.
- 🔎 Dynamic destination search with real-time suggestions.
- 🌐 Automatic Greek–English translation using Argos Translate.
- 👤 User registration, authentication, and search history.
- 🖼️ Destination photo galleries with interactive image viewing.
- 📱 Responsive design for desktop and mobile devices.

## 🛠️ Technologies

**Backend:** Python, Flask, Flask-SQLAlchemy, Flask-Migrate, SQLite

**Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5, Jinja2

**Maps & Navigation:** Leaflet.js, OpenStreetMap, OSRM, Geolocation API

**Translation:** Argos Translate, BeautifulSoup

## ⚙️ Installation

```bash
git clone https://github.com/mikezois1992/ExploreCorfu2026.git
cd ExploreCorfu2026
git lfs install
git lfs pull
python3 -m venv .venv-local
source .venv-local/bin/activate
pip install -r static/requirements.txt
python app1.py
```

## 📂 Project Structure

- `app1.py` — Main Flask application and backend logic
- `templates/` — HTML templates
- `static/css/` — Stylesheets
- `static/js/` — JavaScript functionality
- `static/img/` — Destination images and galleries
- `instance/` — SQLite database files
- `migrations/` — Database migrations

## 👩‍💻 Project Information

**Project:** Explore Corfu

**Category:** Tourism Web Application

**GitHub:** https://github.com/mikezois1992/ExploreCorfu2026.git

---

*Explore Corfu — Walk the Island. Discover the Unseen.*
