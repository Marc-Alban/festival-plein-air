# 🎬 Festival Plein Air

Site vitrine statique pour le festival des films de plein air : programmation, fiches détaillées des films, réservation, contact et actualités.

## 🛠 Technologies

* **HTML5 / CSS3**
* **Bootstrap 4** (CSS + JS, servi localement dans `bootstrap/`)
* **jQuery** (servi localement dans `jquery/`)

## ▶️ Lancement

Aucune installation ni build : ouvrez simplement `index.html` dans un navigateur.

Avec Docker (serveur nginx statique) :

```bash
docker-compose up -d
```

Le site est alors disponible sur `http://localhost:8080/`.

## 🗂 Structure

* `index.html` — page d'accueil
* `pages/` — programmation, réservation, contact, actualités
* `films/` — fiches détaillées des films
* `css/`, `img/`, `fonts/` — styles et assets
* `bootstrap/`, `jquery/` — librairies servies localement
