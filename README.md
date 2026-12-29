# Bien Plié

Site vitrine d'un tacos de quartier fictif. Le site est dans `index.html`, ses polices dans `fonts/` : pas d'installation, pas de compilation.

## Voir le site en local

Double-clique sur `index.html`. Il marche aussi sans Internet.

## Modifier

- Tailles, viandes, sauces, suppléments, carte et horaires : dans le script de `index.html`, sous « données : c'est ici qu'on change la carte ».
- Textes, adresse et téléphone : directement dans le HTML.
- Couleurs et polices : au début du bloc `<style>`, dans `:root`.

Nom, adresse, téléphone, horaires, prix et allergènes sont des exemples.

## Travailler à plusieurs et mettre en ligne

1. La première fois : `git clone https://github.com/Kezzow/bien-plie.git`
2. Avant chaque session : `git pull`
3. Après les modifications : `git add -A`, `git commit -m "description"`, puis `git push`

Chaque push sur la branche `main` met le site en ligne automatiquement sur Vercel.

`vercel.json` empêche Google de référencer cette démo. À retirer si le site devient un vrai site public.
