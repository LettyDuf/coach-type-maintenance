# Mémoire de projet — Outil de diagnostic des types de maintenance

Document de contexte à ajouter à un projet Claude (chat ou Cowork) pour que le raisonnement de conception survive au-delà d'une seule conversation. Rédigé après une série d'itérations avec Claude ; à mettre à jour au fil des évolutions.

**Porteuse du projet :** Lætitia, Lean Agile coach (AXAGILE INC.), en mandat chez Desjardins — Direction Fondations, équipe IT Foundations (Marième, team lead).

**Dépôt :** https://github.com/LettyDuf/coach-type-maintenance
**Licence :** Tous droits réservés (voir `LICENSE` ; modèle de diffusion pas encore arrêté)
**Fichier livrable :** `index.html` (autonome, sans dépendance externe ; les `diagnostic-maintenance*.html` sont des brouillons d'itération conservés hors dépôt)

---

## 1. Vision et objectif

L'équipe de Fondations TI rapporte faire « beaucoup de maintenance » depuis plusieurs mois. Ce terme cache des réalités très différentes (dette technique, incidents, contraintes de conformité, demandes d'amélioration) qui appellent des réponses différentes. L'outil vise à :

- donner à l'équipe (dev, PO, direction) un **vocabulaire commun et mesurable** pour qualifier chaque récit de maintenance ;
- produire une **donnée fiable** exploitable dans le diagnostic de flux et d'OKR en cours (approche Lean Six Sigma / VSM) ;
- rester utilisable par des publics différents : une équipe de dev sénior (besoin de rigueur, zéro infantilisation), un PO (besoin de simplicité et de lien avec la priorisation).

Ce n'est pas un exercice de style : la donnée produite doit pouvoir alimenter un suivi de capacité réel (ex. % de corrective vs perfective dans le temps, façon carte de contrôle SPC).

## 2. Modèle de classification — les 4 types (ISO/IEC 14764)

| Type | Question clé | Gouvernance FR |
|---|---|---|
| Corrective | Le système est-il cassé actuellement ? | MCO |
| Adaptative | Un changement externe est-il imposé (dépréciation, réglementation, fournisseur) ? | MCO |
| Perfective | Est-ce une amélioration demandée par le métier ? | MEV / MCE |
| Préventive | Prévient-on un problème pas encore arrivé ? | Souvent absente des tableaux MCO/MEV — à surveiller |

Chaque type porte un **aide-mémoire** fondé sur une analogie d'entretien automobile — explicitement labellisé comme raccourci mnémotechnique facultatif (pas l'explication de fond), pour ne pas paraître condescendant envers une équipe sénior.

## 3. Arbre de décision (3 questions, affirmatives, sans double négation)

1. **Le système se comporte-t-il comme prévu ?** Non → **Corrective**.
2. **Ce changement est-il imposé par un facteur externe ?** Oui → **Adaptative**.
3. **Ce changement a-t-il été demandé par un utilisateur ou le métier ?** Oui → **Perfective** / Non → **Préventive**.

*Simplification du 2026-07-09 :* la question préalable « le système était-il déjà en production ? » a été supprimée du flux (sa réponse est presque toujours oui en contexte de backlog existant, cf. §7). L'hypothèse par défaut est « déjà en production » ; un lien d'exception « ce récit n'était pas encore en production » couvre le cas rare et classe en *Hors périmètre* sans l'enregistrer.

*Décision de langage :* les questions à la forme négative posées en Oui/Non créent une ambiguïté classique en français (répondre « Oui » à une question négative). Toutes les questions ont été reformulées à l'affirmative.

## 4. Échelle d'urgence — axe indépendant du type (RETIRÉE de l'outil le 2026-07-09)

> **Décision du 2026-07-09 :** l'échelle d'urgence a été retirée de l'outil (boutons au verdict, colonne du journal, export CSV, section de la fiche mémo). Motif : surcharge de l'écran de verdict et du parcours, contraire au principe « juste assez, juste à temps » ; l'équipe ne s'en servait pas. Le contenu ci-dessous est conservé comme référence si le besoin de prioriser réapparaît ; la réintroduction se ferait plutôt côté Journal (tag a posteriori) que dans le flux de diagnostic.

Ajoutée après un retour d'une autre IA, partiellement pertinent (voir §7). L'urgence **s'applique aux 4 types**, pas seulement à l'Adaptative — une corrective ou une préventive peuvent aussi être critiques ou basses.

| Niveau | Définition | Exemple |
|---|---|---|
| Critique | Impact immédiat ou risque majeur imminent | Service indisponible, faille activement exploitée |
| Élevée | Risque important à court terme | Certificat qui expire bientôt, capacité presque saturée |
| Normale | Travail important mais planifiable | Fin de support annoncée dans plusieurs mois |
| Basse | Opportunité sans échéance forte | Optimisation mineure, amélioration ergonomique |

*Décision d'implémentation :* tag **optionnel, en un clic**, appliqué après le verdict — pas une question forcée dans l'arbre. Une version antérieure forçait une sous-question uniquement après Adaptative ; elle a été retirée parce qu'elle (a) ne couvrait pas les 3 autres types et (b) ralentissait le diagnostic sans qu'on demande cette lenteur.

## 5. Cas complexes et zones grises (documentés dans l'outil)

- **CVE / faille de sécurité** — déjà exploitée ou incident constaté → Corrective (urgence Critique). Pas encore exploitée mais échéance externe non négociable → Adaptative (urgence Élevée/Normale selon délai). Hygiène sans menace → Préventive (urgence Basse).
- **Migration majeure (ex. Camunda 7 → 8)** — n'est pas un seul type : chaque ticket se classe selon sa propre raison d'être, pas selon le nom du projet. Fin de support qui force la main → Adaptative. Nouvelles capacités demandées sans contrainte de fin de vie → Perfective. Le champ **Initiative** du Diagnostic regroupe ces tickets pour une lecture globale sans sacrifier la rigueur individuelle.
- **Facteurs multiples sur un même ticket** — règle de priorité : la contrainte externe prime toujours. Test : *si la contrainte n'existait pas, ferait-on ce travail maintenant ?* Si non → Adaptative, même si le résultat apporte aussi de la valeur.
- **Refactoring** — nécessaire pour livrer une story précise → dans le perfective de cette story. Indépendant → Préventive.
- **Incident d'infrastructure sans changement de code** — hors de cette taxonomie, à compter à part (Ops/Incident).
- **Régression** — toujours classée par la nature du symptôme (comportement violé) → Corrective, même si la cause vient d'une livraison récente de l'équipe.

## 6. Fonctionnalités de l'outil (4 onglets)

- **Fiche mémo** — les 4 types (question clé, exemple, valeur, aide-mémoire), cas complexes. La ligne « Valeur » (ajoutée le 2026-07-09, formulations validées par Lætitia) explicite ce que chaque type protège ou crée, pour outiller la conversation de priorisation avec le PO sans ajouter d'interaction : corrective protège le revenu et la confiance, adaptative la continuité, perfective crée de la valeur nouvelle, préventive protège la capacité future.
- **Diagnostic** — arbre guidé de 3 questions, repères contextuels (question clé + exemple) affichés à chaque étape (réutilisent les données des types, pas de duplication), champ Initiative, lien d'exception « pas encore en production », raccourcis clavier O/N.
- **Calibrage** (anciennement « Entraînement ») — 12 cas dont une paire CVE et une paire Camunda contrastée. Reformulé en exercice d'alignement d'équipe : pas de score noté, pas de badges (« Apprenti/Compagnon/Maître » retirés) — un **taux d'alignement**, un vocabulaire d'« écart avec la référence » plutôt que « faux ». Décision prise spécifiquement parce que l'outil est destiné à une équipe **sénior** : le gamification à outrance risquait de paraître infantilisant.
- **Journal de bord** — historique (titre, initiative, catégorie, horodatage), justification par récit conservée et consultable au survol (auditabilité pour public exigeant), export CSV complet, répartition par initiative.

## 7. Décisions de conception et leurs raisons

- **Simplification Lean du 2026-07-09** — retrait de l'échelle d'urgence et de la question de mise en production (remplacée par une hypothèse par défaut + lien d'exception). Règle retenue : ne garder à l'écran que ce dont l'utilisateur se sert pour classer, juste assez, juste à temps. Les deux retraits sont réversibles, le domaine et DECISIONS en gardent la trace.
- **Un seul type par ticket, pas de tags multiples** — une règle de priorité explicite (contrainte externe > amélioration désirée) a été préférée à un classement multi-choix, pour ne pas complexifier la mesure Lean Six Sigma. Réversible si l'équipe le demande.
- **Q1 (comportement conforme) reste obligatoire à chaque fois**, contrairement à Q0 — c'est la question qui fait le vrai travail de discrimination (la réponse varie d'un ticket à l'autre), alors que Q0 est presque toujours « oui » une fois en contexte de backlog existant.
- **Retour d'une autre IA sur le modèle (reçu et évalué)** : critique de « mélange de deux référentiels » (ISO logiciel vs vocabulaire de maintenance industrielle des actifs physiques — « conditionnelle/prédictive/améliorative ») jugée **non applicable** à cet outil : ces termes n'ont jamais été introduits ici. En revanche, la proposition d'une échelle d'urgence séparée était juste et a été intégrée (voir §4).
- **Identité visuelle** — passée d'un registre « atelier de garage » (cohérent avec l'analogie voiture) à un registre plus « chic/luxueux » à la demande de l'utilisatrice : encre profonde, papier ivoire, filet doré, sceau circulaire à chiffres romains (I à IV, dans l'ordre exact de l'arbre de décision — la numérotation encode une vraie information). Bugs corrigés en cours de route : superposition (chiffre en position absolue chevauchant un texte de gouvernance long — corrigé par une ligne d'en-tête flex), grille asymétrique (3 cartes + 1 orpheline — corrigée par une grille 2×2 forcée), couleurs trop proches (corrigé par des teintes plus écartées + remplissage plein plutôt que simple contour).
- **L'analogie voiture** — relabellisée « Aide-mémoire » (pas « Analogie »), stylée en plus petit/italique/atténué, avec une phrase explicite précisant que c'est un raccourci facultatif — décision prise après une discussion sur le risque qu'une équipe sénior se sente infantilisée par l'outil.
- **Propriété intellectuelle** — l'outil a été conçu dans le cadre du mandat de coaching chez Desjardins/Orchestrix ; avant publication publique (GitHub, licence CC), vérifier la clause de PI du contrat d'emploi/consultation.
- **Licence : « Tous droits réservés »** (remplace la piste CC BY-NC-SA 4.0 envisagée un temps). Le modèle de diffusion n'est pas arrêté (accès payant, licence à des organisations, vitrine gratuite) ; une mention restrictive garde toutes les options ouvertes, alors qu'une licence CC serait irrévocable. Le dépôt reste visible à des fins de démonstration et de portfolio, sans que cette visibilité vaille licence d'utilisation.

## 8. Architecture technique

JavaScript vanille organisé en couches inspirées de l'architecture hexagonale, dans un unique fichier HTML autonome :

- **Domaine** — règles de classification pures (types, arbre de décision, échelle d'urgence, indices de zones grises), aucune dépendance au DOM.
- **Ports/Adaptateurs** — stockage en mémoire (remplaçable par un adaptateur API Jira sans toucher au domaine), export CSV, échappement HTML contre l'injection.
- **Application** — service de journal (enregistrement, tag d'urgence a posteriori, statistiques).
- **Composition** — câblage des onglets et des évènements.

Aucune dépendance externe (aucun CDN), aucune donnée ne quitte le navigateur, tout texte affiché est échappé.

**Limite connue :** le journal est en mémoire de session uniquement (pas de persistance entre visites) — l'export CSV est le contournement actuel pour la continuité entre séances.

## 9. Distribution

- Dépôt GitHub créé : `LettyDuf/coach-type-maintenance`, avec `LICENSE`, `README.md`, `diagnostic-maintenance.html`.
- Renommage en `index.html` : fait. Activation de GitHub Pages pour un lien public partageable : toujours à confirmer.

## 10. Clarifications produit importantes (pour éviter la confusion)

- Cette conversation se déroule dans le **chat classique de claude.ai**, pas dans l'application Cowork.
- Les **projets Cowork sont locaux** (stockés sur l'ordinateur, pas de synchronisation cloud). Importer un projet de chat vers Cowork ne transfère que les **fichiers et instructions**, jamais le raisonnement d'une conversation — d'où ce document.
- Les fichiers produits par Claude en conversation vivent dans un **espace de travail temporaire** ; ils ne s'écrivent jamais automatiquement sur le disque de l'utilisatrice. Chaque mise à jour doit être **retéléchargée manuellement**, puis repoussée sur GitHub si le dépôt doit rester à jour.

## 11. Évolutions souhaitées / pistes non réalisées

- Mettre à jour le tableau/courriel destiné au PO pour y intégrer l'échelle d'urgence (discuté, pas encore livré).
- Activer GitHub Pages pour un lien de partage direct (discuté, pas encore confirmé fait).
- Adaptateur Jira réel en remplacement du stockage en mémoire (anticipé par l'architecture en ports/adaptateurs, non développé — limites d'authentification/CORS à anticiper pour un fichier HTML statique autonome).
- Mode « sobre » sans calibrage ludique, si la couche pédagogique ne passe pas bien avec une équipe donnée (non développé, resterait simple à ajouter en configuration).
- Reconsidérer le classement multi-type par ticket si l'équipe juge la règle de priorité insuffisante en pratique.
