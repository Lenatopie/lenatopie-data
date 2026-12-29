# Site Lenatopie : mise en ligne sur GitHub

Ce dossier contient tout le site : un seul fichier, `index.html` (les photos et le logo sont à l'intérieur).

## Mettre le site en ligne (test)

1. Crée un compte GitHub, puis un dépôt **public** (par exemple `lenatopie-site`).
2. Sur la page du dépôt : « Add file » puis « Upload files ». Glisse le fichier **`index.html`** (pas le zip), puis clique sur « Commit changes ».
3. Va dans « Settings » puis « Pages ». Dans « Source », choisis « Deploy from a branch », la branche `main` et le dossier `/ (root)`, puis « Save ».
4. Attends quelques minutes. L'adresse du site s'affiche en haut de la page « Pages » (de la forme `compte.github.io/depot`).

## Mettre à jour le site

Remplace simplement `index.html` : « Add file », « Upload files », même nom de fichier, « Commit changes ». GitHub remplace l'ancienne version.

## À savoir

- L'espace admin (identifiant `admin`, mot de passe `admin`) est une démonstration : les ajouts ne sont visibles que sur l'appareil de la personne connectée. L'enregistrement pour tous les visiteurs, via GitHub, sera dans la prochaine version.
- Les formulaires HelloAsso (Dons et Parrainage) s'affichent une fois le site en ligne.
- Logos des partenaires : crée un dossier `logos` dans le dépôt et dépose-y les images au format PNG, nommées d'après le partenaire en minuscules, sans accents ni espaces (par exemple `aude-miard.png`, `studio-77-toulouse.png`). Elles remplaceront automatiquement les initiales.
