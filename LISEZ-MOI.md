# Site « Téléphone multilingue » : à quoi sert chaque fichier

- **index.html** : la page du site (tout le texte que vous lisez). C'est le seul fichier à relire.
- **robots.txt** : dit à Google et aux assistants IA (ChatGPT, Claude, Gemini, Perplexity…) qu'ils ont le droit de lire le site.
- **sitemap.xml** : la liste des pages du site, que l'on donnera à Google Search Console.
- **llms.txt** : un résumé du service écrit spécialement pour les assistants IA.
- **netlify.toml** : quelques réglages pour l'hébergeur Netlify.

## À compléter avant la mise en ligne

Les éléments surlignés en jaune sur la page, et dans tous les fichiers :

1. Le nom de domaine : remplacer partout `www.votre-domaine.fr`.
2. L'e-mail de contact : `contact@votre-domaine.fr`.
3. Le numéro de téléphone : `+33 0 00 00 00 00`.
4. Confirmer le nom de la société (Sogedicom).
5. Les mentions légales (obligatoires en France).

## Plus tard : les autres langues

Chaque langue aura son dossier : `/en/`, `/tr/`, `/es/`… avec une copie traduite de index.html.
Les lignes `hreflang` (dans index.html et sitemap.xml) indiqueront à Google quelle version montrer à qui.
