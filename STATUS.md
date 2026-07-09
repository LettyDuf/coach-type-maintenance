# STATUS : Coach types de maintenance

*Mis à jour : 2026-07-09 (après-midi)*

## Fait

- `index.html` mis à jour avec la dernière itération, puis simplifié (esprit Lean, demande de Lætitia) :
  - échelle d'urgence retirée partout (verdict, journal, CSV, fiche mémo) ; référence conservée dans DECISIONS §4 ;
  - question « déjà en production ? » et sa coche supprimées ; hypothèse par défaut + lien d'exception « pas encore en production » ;
  - l'écran de verdict ne montre plus que : sceau du type, justification, bouton « Classer un autre récit ».
- Tirets longs éliminés de l'interface, rendu et parcours complet revérifiés en navigateur (diagnostic 2 questions → verdict → journal, exception hors périmètre, zéro erreur JS).
- Doublons supprimés (`diagnostic-maintenance_1 2.html`, `diagnostic-maintenance_7.html`).
- DECISIONS mis en cohérence : licence « Tous droits réservés », livrable `index.html`, arbre à 3 questions, retraits du 2026-07-09 consignés.
- Ligne « Valeur » ajoutée aux 4 fiches de la Fiche mémo (contenu statique, formulations validées par Lætitia) : ce que chaque type protège ou crée, pour la conversation de priorisation avec le PO. Rendu vérifié.

## En cours

- Commit et push Git à faire depuis le Terminal de Lætitia (le bac à sable ne peut pas écrire dans Git) : `index.html`, `README.md`, `LICENSE`, `STATUS.md`, `DECISIONS coach maintenance.md`.

## Prochain pas (non arbitrés)

1. Accessibilité : justification consultable au clic (pas seulement au survol) ; navigation aux flèches sur les onglets.
2. Persistance du journal en `localStorage` (un rafraîchissement efface tout aujourd'hui).
3. GitHub Pages : activation toujours à confirmer.

## Écarté (2026-07-09)

- Échelle d'urgence dans le flux de diagnostic : surcharge, non utilisée. Si le besoin revient, réintroduire côté Journal (tag a posteriori), pas dans le flux.
- Exercer l'urgence dans le Calibrage : caduc suite au retrait ci-dessus.
