# Prompteur (branche `prompteur`)

Prompteur vidéo pour téléphone : caméra avant ou arrière, texte qui défile près de l'objectif, enregistrement direct en MP4.
Page servie par GitHub Pages depuis cette branche. La branche `main` (stock.json de la boutique) n'est pas concernée.

## Ajouter un texte (procédure pour Claude)

1. Cloner la branche `prompteur` de `sabrinamaisonesclavissat-boop/esclavissat-stock`.
2. Dans `textes.json`, insérer le texte EN TÊTE du tableau `textes` :
   `{ "id": "AAAA-MM-JJ-mot-cle", "titre": "Titre court", "date": "JJ/MM/AAAA", "texte": "..." }`
   - `id` unique ; paragraphes séparés par `\n\n` ; pas de mise en forme Markdown.
   - Mettre `maj` à la date du jour. Garder au plus 30 textes (supprimer les plus anciens).
3. Vérifier que le JSON est valide, committer, pousser sur `prompteur`. Le texte apparaît dans la page en une à deux minutes (bouton « Actualiser »).

Dépôt public : jamais de prix, nom de client, adresse ou mot de passe dans un texte.
