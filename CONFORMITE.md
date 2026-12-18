# Conformité — THE HUNT 2D (jeux-the-hunt) — 18/12/2026

Retour arrière : `git checkout avant-conformite-2026-12` (tag sur l'ancien HEAD local a49800f ; la branche conformite est basée sur origin/main 013473f, qui est ce que Vercel sert).

## Corrigé
- `/mentions-legales.html` (mentions LCEN, confidentialité, droits, CNIL) + lien discret en bas du menu.
- Âge : « conseillé à partir de 12 ans » (survie spatiale, tirs sur vaisseaux, aucun sang ni violence réaliste). Aucune donnée collectée, donc pas de contrainte d'âge RGPD.
- Google Fonts supprimé : Orbitron et Rajdhani auto-hébergées (`/fonts`, licences OFL), service worker mis à jour (v8).
- En-têtes de sécurité (vercel.json) dont HSTS ; CSP en Report-Only (à durcir après test).
- `.gitignore` : packs Craftpix `space-shooter-*` et `.claude/` exclus du suivi pour l'avenir.

## Licences
- Craftpix (space-shooter-creation-kit-pixel-art, space-shooter-game-kit) : les deux License.txt ne contiennent que le lien craftpix.net/file-licenses. Cette licence autorise l'usage dans des jeux gratuits ou commerciaux, mais interdit de redistribuer les fichiers sources (donc pas de packs dans un dépôt PUBLIC). Aucune preuve d'achat/téléchargement trouvée sur le Mac : [À COMPLÉTER : retrouver la facture/compte Craftpix de Mathieu et la ranger au Drive].
- Les packs n'ont jamais été commités (vérifié : aucun fichier craftpix/space-shooter suivi par git, historique compris sur main).
- Polices : OFL (Orbitron, Rajdhani). Sons : voir README.

## À savoir (travail non commité de Mathieu)
L'arbre principal contient 22 modifications non commitées (assets/, skins, js/assets.js…). Elles ne sont pas touchées. Quand Mathieu commitera, il devra fusionner `conformite-2026-12` (conflits probables sur .gitignore, index.html, css/styles.css, sw.js). Seuls les sprites réellement utilisés (`assets/`) devraient être publiés, et après vérification de la preuve d'achat.

## Reste
- E-mail : irkeedia.com@gmail.com (aucun e-mail dans le projet) : à confirmer.
- Dépôt GitHub PUBLIC : le passer en privé serait prudent dès que `assets/` sera commité (Craftpix interdit la redistribution des sources).
