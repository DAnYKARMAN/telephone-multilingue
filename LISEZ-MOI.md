# Site TELEFONIA : à quoi sert chaque fichier

- **index.html** : la page d'accueil du site.
- **confidentialite.html** : la page Confidentialité et RGPD (à faire valider par un avocat ou un DPO).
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
6. La page Confidentialité : nom et adresse de la société, e-mail, DPO, liste des prestataires, durées à confirmer.

## Plus tard : les autres langues

Chaque langue aura son dossier : `/en/`, `/tr/`, `/es/`… avec une copie traduite de index.html.
Les lignes `hreflang` (dans index.html et sitemap.xml) indiqueront à Google quelle version montrer à qui.
