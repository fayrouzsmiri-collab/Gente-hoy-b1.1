# Camino B1 · Español con Gente Hoy

Petite appli web (style Duolingo) pour réviser l'espagnol niveau B1, basée directement sur le contenu de **Gente Hoy 2 – Libro del alumno** (unités 0 à 5) : verbes type *gustar*, conditionnel, contraste imparfait/indéfini/plus-que-parfait, impératif de santé, *se* impersonnel et subjonctif dans les relatives.

Un seul fichier `index.html` (HTML + CSS + JS), sans dépendance externe autre que les polices Google Fonts — aucune installation nécessaire.

## Mettre la page en ligne avec GitHub Pages

1. Crée un nouveau dépôt sur GitHub (ex. `camino-b1`).
2. Mets `index.html` (et ce `README.md`) à la racine du dépôt.
3. Dans le dépôt : **Settings → Pages**.
4. Sous *Build and deployment* : source = **Deploy from a branch**, branche = `main`, dossier = `/ (root)`.
5. Sauvegarde. Après une minute ou deux, la page est accessible à :
   `https://<ton-nom-utilisateur>.github.io/camino-b1/`

## En local

Ouvre simplement `index.html` dans un navigateur — aucun serveur requis.

## Progression

La progression (étoiles par unité, XP, série de jours) est sauvegardée dans le `localStorage` du navigateur — donc propre à chaque appareil/navigateur, sans compte ni base de données.

## Étendre le contenu

Tout le contenu pédagogique est dans le tableau `UNITS` en haut du `<script>` de `index.html`. Chaque unité a :
- un résumé de grammaire (`grammar`, affiché en encadré dépliable),
- une liste de `questions` (type `mcq` = choix multiple, ou `fill` = réponse à compléter, avec une ou plusieurs réponses acceptées dans `answer`).

Ajouter une unité 6 (par ex. sur le manuel de travail / *libro de trabajo*) consiste juste à ajouter un objet au tableau `UNITS`.
