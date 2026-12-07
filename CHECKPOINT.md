# CHECKPOINT — Gestionnaire de Budget Personnel

## État actuel : Session 2026-12-07 — TERMINÉ ✅

---

### 2026-12-07 — Résumé de la session (état final)
- **Supabase** relancé + ping quotidien automatique via GitHub Actions (`.github/workflows/keepalive.yml`)
- **Carte Trading** (version finale, `app.js?v=21`) :
  - liste des comptes de trade → **Gagné ce mois** = somme (hors budget salaire : ni Total charges ni Reste à vivre)
  - **Dispatch du gain** en € : Capital perso / De côté (→ Sous de côté) / Bourse / Voyage → cumuls persistants ; **Reste à dispatcher** = Gagné ce mois − déjà dispatché ; dispatch en plusieurs fois, jamais au-delà du reste
  - **Déjà gagné** + **Total gagné** (cumul, reporté chaque mois)
- **Fix** : les charges fixes sont maintenant reportées au changement automatique de mois (même règle que le reset manuel)
- **Fix mobile** : bouton × des lignes Abonnements / Trading qui sortait de la carte
- Formule impérative finale : `Total charges = Loyer + Nourriture + Assurance + Essence + Factures + Autres + Abonnements` (inchangée par rapport au début de session)
- Les étapes intermédiaires ci-dessous (Investissement dans Mes données, carte Investissement, Compte de trade avec capital/retrait) ont été remplacées par la version finale

### 2026-12-07 — Supabase relancé + ping automatique quotidien
- [x] Supabase de nouveau en pause (domaine introuvable puis HTTP 521) après ~2 mois d'inactivité → relancé via le dashboard (Restore project) → `/auth/v1/health` et `/rest/v1/budget_data` répondent 200
- [x] Workflow GitHub Actions `.github/workflows/keepalive.yml` : ping quotidien de `budget_data` (06:17 UTC) avec la clé publishable, tourne sur les serveurs GitHub (indépendant du PC) ; échoue avec un message clair si Supabase ne répond pas 200 ; lançable à la main (`workflow_dispatch`)
- [x] Commit des mises à jour `CLAUDE.md` / `CHECKPOINT.md`
- [x] **Nouvelle catégorie « Investissement (€) »** dans Mes données (après Factures) : comptée dans Total charges (donc réduit Reste à vivre et Capacité d'épargne), segment rose `#ec4899` dans le graphique, sauvegardée localStorage + Supabase, conservée au changement de mois comme les autres charges fixes ; formule `CLAUDE.md` mise à jour
- [x] Cache-buster : `app.js?v=16`
- [x] Tests Playwright en local (Supabase simulé, desktop 1280 + mobile 375) — PASS (2000 − 600 − 120 − 150 → Total charges 870 €, Reste à vivre 1 130 €, segment graphique 150 €, persistance après reload, aucun débordement, aucune erreur console)
- [x] Commit `616f87f` poussé, GitHub Pages redéployé (`app.js?v=16` servi) — mêmes tests Playwright rejoués sur le site en ligne — PASS
- [x] **Carte « Investissement » dédiée** (remplace le champ sous Factures, retiré de Mes données) : liste de placements (nom + montant mensuel, clé synchronisée `budgetInvestments`, persistante comme Abonnements), « Investi ce mois » = somme → Total charges + segment graphique ; champ « Déjà investi » (`dejaInvesti`, persistant) ; « Total investi » = Déjà investi + Investi ce mois ; au changement de période, Investi ce mois s'ajoute à Déjà investi (archivé : `investissement`, `totalInvesti`) ; reprise auto de l'ancien champ v16 en placement « Investissement » ; carte repliable
- [x] **Fix mobile** : `.subs-name` sans `min-width: 0` poussait le bouton × hors de la carte à 375 px (Abonnements aussi) → corrigé
- [x] Cache-buster : `app.js?v=17`, `style.css?v=5`
- [x] Tests Playwright en local (Supabase simulé, 1280 + 375) — 24/24 PASS (ajout/suppression placements, totaux 150 / 2 150 €, Total charges 870 €, graphique, persistance + état replié, migration ancien champ, report Déjà investi 1 000 + 200 → 1 200 au changement de période, aucun débordement, aucune erreur console)
- [x] Commit `39f448b` poussé, GitHub Pages redéployé (`app.js?v=17`, `style.css?v=5`) — 24/24 PASS rejoués sur le site en ligne
- [x] **Bloc « Compte de trade »** dans la carte Investissement : Capital du compte de trade (`tradeCapital`), Retrait ce mois (`tradeRetrait`) réparti en € entre Capital perso / De côté / Bourse / Voyage (`tradeMontant*`, « Réparti : X / Y » en orange si ≠), bouton « Appliquer le retrait » → capital − retrait, De côté → Sous de côté, Capital perso / Bourse / Voyage → cumuls persistants éditables (`cumulPerso/Bourse/Voyage`), champs du retrait vidés. Hors budget salaire (Total charges / Reste à vivre inchangés). Capital + cumuls reportés au changement de période et conservés au reset manuel ; retrait dans `RESET_IDS`
- [x] Cache-buster : `app.js?v=18`
- [x] Tests Playwright en local (1280 + 375) — 24/24 PASS (avertissement réparti ≠ retrait, apply 5000 − 1000 → 4000, Sous de côté 500 + 300, cumuls, 2e retrait cumulé, Total charges / Reste à vivre inchangés, persistance, changement de période, reset manuel, aucun débordement, aucune erreur console) + non-régression carte Investissement 24/24 PASS
- [x] Commit `f44128b` poussé, GitHub Pages redéployé (`app.js?v=18`) — 24/24 PASS rejoués sur le site en ligne
- [x] **Fix report des charges fixes** : au changement automatique de période, loyer / nourriture / assurance / essence / factures / autres repartaient vides (seuls Sous de côté / Dette restante étaient reportés). Désormais même règle que le reset manuel : tout champ hors `RESET_IDS` est reporté (`archiveAndReset`). Cache-buster `app.js?v=19`. Tests Playwright en local — 7/7 PASS (charges fixes reportées, champs du mois remis à zéro, Sous de côté / Dette / Déjà investi / capital trade / cumuls reportés, Total charges du nouveau mois 1 250 €, archive OK, pas de double report après reload, aucune erreur console) + non-régression 24/24 + 24/24 — commit `5d97eae` poussé, `app.js?v=19` servi en ligne, tous les tests rejoués sur le site en ligne — PASS
- [x] **« Gagné ce mois » à la place de « Investi ce mois »** (gains du trading) : carte renommée **Trading** ; liste = sources de gain (« + Ajouter un gain ») ; libellés Gagné ce mois / Déjà gagné (avant ce mois) / Total gagné ; ids et clés internes inchangés (`budgetInvestments`, `dejaInvesti`, `investissement`) pour ne perdre aucune donnée. ⚠️ **Formule impérative modifiée** : le gain sort de Total charges (et du graphique) — il n'est ni une charge ni un revenu du budget salaire ; l'argent du trading entre via le retrait du Compte de trade. Cache-buster `app.js?v=20`
- [x] Tests Playwright en local (1280 + 375) — PASS : libellés, Total charges 720 € (600 + 120, gain 150 exclu), Reste à vivre 1 280 €, plus de segment Investissement, report Déjà gagné au changement de période, migration, persistance, aucun débordement, aucune erreur console + non-régression Compte de trade 24/24 et report charges fixes 7/7
- [x] Commit `a293e2d` poussé, `app.js?v=20` servi en ligne — tous les tests rejoués sur le site en ligne — PASS
- [x] **Dispatch du gain du mois** (clarification utilisateur : « un total de ce que j'ai fait avec les comptes ce mois, puis dispatch où je veux ») : la liste = comptes de trade (« + Ajouter un compte ») ; **Gagné ce mois** = somme ; le dispatch Capital perso / De côté / Bourse / Voyage part directement de ce total (champs « Capital du compte de trade » et « Retrait ce mois » retirés) ; nouveau compteur caché `gainDispatche` (RESET_IDS) → « Reste à dispatcher » = Gagné ce mois − déjà dispatché ; dispatch en plusieurs fois, refusé si > reste ; ordre de la carte : comptes → Gagné ce mois → dispatch → Reste à dispatcher → Cumuls → Déjà gagné → Total gagné. Aucune formule impérative modifiée. Cache-buster `app.js?v=21`
- [x] Tests Playwright en local (1280 + 375) — 29/29 PASS (somme des comptes 800 + 200, sur-dispatch refusé, dispatch partiel puis complet, Sous de côté / cumuls, Total charges / Reste à vivre inchangés, persistance, changement de période : Déjà gagné + cumuls reportés, déjà dispatché remis à zéro, aucun débordement, aucune erreur console) + non-régression carte 24/24 et report charges fixes 7/7
- [x] Commit `d91f952` poussé, `app.js?v=21` servi en ligne — tous les tests rejoués sur le site en ligne — PASS

> ⚠️ GitHub désactive les workflows planifiés après 60 jours sans activité sur le dépôt (email envoyé, réactivation en un clic dans l'onglet Actions).

---

### 2026-10-02 — Bug fix : mettre de côté créait une dette
- [x] **Bug** : "Appliquer la répartition" ajoutait la part Sous de côté au même accumulateur (`chargesPonctuelles`) que les remboursements de dette → elle s'affichait dans "Remboursé ce mois", dans le segment "Remboursements" du graphique, et le bouton "Annuler" (Corriger un remboursement) la rajoutait à Dette restante
- [x] Nouvel accumulateur caché `misDeCoteMois` (persisté, remis à zéro chaque mois) ; `chargesPonctuelles` ne contient plus que la dette ; Reste à vivre soustrait les deux (formule inchangée en résultat)
- [x] Affichage "Mis de côté ce mois" dans la carte Répartition + segment "Mis de côté" dans le graphique
- [x] Cache-buster : `app.js?v=15`
- [x] Tests Playwright en local (Supabase simulé, le projet Supabase réel répond 521 / probablement en pause) — PASS (100 % sous de côté + Annuler → dette inchangée, persistance après reload, aucun débordement mobile, aucune erreur console)
- [x] Commit `21b14dd` poussé sur GitHub, GitHub Pages redéployé (`app.js?v=15` servi en ligne)
- [x] **Supabase relancé** : le projet était en pause (HTTP 521) après ~3 mois d'inactivité (offre gratuite = pause après ~1 semaine sans activité) ; relancé via le dashboard (Restore project) → `/auth/v1/health` et `/rest/v1/budget_data` répondent 200
- [x] Tests Playwright sur le site en ligne — PASS (écran de connexion OK, faux login → "Email ou mot de passe incorrect.", scénario mis de côté + Annuler → dette inchangée, aucune erreur console)
- [x] Vérifié par l'utilisateur avec son vrai compte : ça marche
- [x] `CLAUDE.md` réécrit pour refléter l'état réel : comptes + synchro Supabase, clés synchronisées, alerte pause Supabase, liste des fonctionnalités, période/reset, structure de fichiers, règles de travail (propose, cache-buster, tests avec Supabase simulé)
- [x] Ping automatique quotidien de Supabase → fait le 2026-12-07 (voir ci-dessus)

> 💡 Si la connexion ne marche plus : tester d'abord `https://pgocmfqnatzsxyihkjra.supabase.co/auth/v1/health` — un 521 = projet Supabase en pause, à relancer depuis le dashboard.

---

### 2026-07-09 — Carte Comparaison inversée
- [x] **Carte Comparaison inversée** : la valeur du **mois en cours** est désormais affichée en gros (titre de la carte = mois en cours) ; le mois précédent + la variation sont affichés en petit sur chaque ligne (`{mois} : {valeur} ({±delta})`) au lieu de la valeur du mois précédent en gros
- [x] Cache-buster : `app.js?v=14`
- [x] Tests Playwright en local — PASS (carte visible, valeurs mois en cours 1 070 € / 930 € / 1 968 € en gros, ligne "juin 2026 : … (+delta)", aucune erreur console)

> Le retrait du champ "Remboursement mensuel (€)" avait déjà été effectué dans une session antérieure (formule sans `dette`, avec `essence`).

---

## Journal de progression

### 2026-06-18 — Projet v1.0 livré
- [x] Rédaction de la spec complète (CLAUDE.md)
- [x] Création des skills `/audit` et `/impact`
- [x] Initialisation git + dépôt GitHub (budget-spa)
- [x] Phase 1 — Conception UI (index.html + style.css)
- [x] Phase 2 — Saisies et calculs (app.js)
- [x] Phase 3 — Graphiques Chart.js + sessionStorage (intégré Phase 2)
- [x] Phase 4 — Tests et recette Playwright — PASS

### 2026-06-21 — Prime, Abonnements, Objectif d'épargne
- [x] Prime : montant ponctuel réparti en % entre Épargne / Sous de côté / Reste à vivre / Dette, avec avertissement si répartition ≠ 100 %
- [x] Abonnements : liste dynamique (nom + montant, ajout/suppression), total intégré au calcul de Total charges et au graphique
- [x] Objectif d'épargne long terme : nom + montant cible, barre de progression (Sous de côté ÷ cible), estimation du temps restant via la nouvelle métrique "Capacité d'épargne" (Salaire − Total charges)
- [x] Persistance localStorage indépendante du reset mensuel pour Abonnements et Objectif d'épargne (comme Sous de côté)
- [x] Tests Playwright end-to-end en local — PASS (calculs croisés, alerte, reset, reload)
- [x] Déploiement GitHub Pages + tests Playwright end-to-end rejoués sur le site en ligne — PASS, aucune erreur console

### 2026-06-22 — Section Dette dédiée
- [x] Le champ "Dette / Remboursement" est sorti de "Charges fixes" et déplacé dans une nouvelle carte "Dette" (comme Abonnements/Objectif d'épargne)
- [x] Nouveau champ "Dette restante (total)" : solde persistant indépendant du reset mensuel (même comportement que Sous de côté)
- [x] Nouveau champ "Remboursement ponctuel" + bouton "Appliquer au total" pour soustraire un montant supplémentaire de la dette restante à la volée
- [x] Remboursement mensuel fixe inchangé : toujours compté dans le Total charges
- [x] Tests Playwright en local — PASS (un seul input #dette, calcul du total inchangé, remboursement ponctuel réduit le solde et vide le champ, persistance après reload, aucune erreur console)
- [x] Nouvelle section "Répartition du reste à vivre" : recap Total charges + Reste à vivre disponible, répartition en % entre Sous de côté et Dette, bouton "Appliquer" qui ajoute le montant calculé à Sous de côté et le déduit de Dette restante
- [x] Clôture du mois (reset manuel + reset auto au changement de mois) : le montant "Objectif d'épargne mensuelle" est désormais cumulé automatiquement dans "Sous de côté" avant le report, au lieu d'être perdu
- [x] Tests Playwright en local — PASS (dispatch reste à vivre calculé et appliqué correctement, persistance après reload, cumul épargne→sous de côté vérifié au reset, aucune erreur console)
- [x] Suppression du champ "Objectif d'épargne mensuelle" (et du cumul automatique vers Sous de côté introduit juste au-dessus, devenu obsolète) : le suivi de l'épargne se fait désormais uniquement via Sous de côté / Objectif long terme / Répartition du reste à vivre
- [x] Formule mise à jour : `Reste à vivre = Salaire − Total charges` (sans soustraction d'épargne) ; "Taux d'épargne" et la barre de progression épargne associée supprimés (résultats, graphique, comparaison mensuelle)
- [x] `CLAUDE.md` et `skills/audit.md` / `skills/impact.md` mis à jour pour rester cohérents (formules, EF-03/EF-07 retirées, sessionStorage → localStorage)
- [x] Nouveau skill `skills/propose.md` : impose un plan structuré + "go" explicite de l'utilisateur avant toute implémentation de changement non trivial
- [x] Tests Playwright en local — PASS (champs supprimés absents du DOM, formules recalculées correctement, dispatch/dette/reset toujours cohérents, aucune erreur console)
- [x] **Bug fix Prime** : la répartition était en %, donc taper "500" dans chaque colonne avec une prime de 2000€ donnait 2000×500÷100 = 10 000€ par colonne au lieu d'une erreur claire. Remplacé par des montants en € directs (`primeMontantEpargne/SousDecote/Reste/Dette`) avec un total "Réparti : X € / Y €" et avertissement si le total ≠ montant de la prime
- [x] Tests Playwright en local — PASS (reproduction exacte du bug signalé confirmée corrigée, sur-allocation détectée avec avertissement, anciens champs % absents, aucune erreur console)
- [x] **Bug fix mobile — "CSS grid blowout"** : les cartes (`.card`) et `.form-group` n'avaient pas `min-width: 0`, ce qui empêchait les grilles imbriquées (Prime, Dispatch, etc.) de rétrécir correctement sur petit écran → débordement horizontal sur mobile. Corrigé en ajoutant `min-width: 0` sur `.card` et `.form-group` ; retiré aussi un `white-space: nowrap` inutile sur `.btn-apply-debt`
- [x] **Bouton "Appliquer" ajouté sur Prime** (comme Dette et Répartition du reste à vivre) : Épargne + Sous de côté de la prime s'ajoutent ensemble à Sous de côté, Dette se soustrait de Dette restante, Reste à vivre ne touche aucun compteur. Tous les champs Prime se vident après application
- [x] Tests Playwright en local — PASS (zéro élément en débordement sur mobile et desktop, apply Prime calculé et persisté correctement après reload, aucune erreur console)
- [x] **Nouvelle section "Conseils"** : liste de suggestions basées sur des règles calculées à partir des données saisies — loyer > 33% du salaire, Sous de côté < 3 mois de charges, dette restante sans remboursement mensuel ou remboursement > 24 mois, abonnements > 10% du salaire, capacité d'épargne non répartie ce mois, aucun objectif d'épargne défini ; message positif si rien ne se déclenche
- [x] Tests Playwright en local — PASS (chaque règle déclenchée et vérifiée individuellement, cas équilibré → message succès, aucun débordement mobile, aucune erreur console)

---

## Phases

| Phase | Description | Statut |
|-------|-------------|--------|
| 0 | Initialisation, spec, skills | ✅ Terminé |
| 1 | Conception UI | ✅ Terminé |
| 2 | Saisies et calculs | ✅ Terminé |
| 3 | Graphiques + sauvegarde | ✅ Terminé (intégré Phase 2) |
| 4 | Tests et recette | ✅ PASS — Playwright 33/33 |
| + | Champs Autres + Factures + Sous de côté | ✅ Terminé |
| + | Réinitialisation mensuelle auto | ✅ Terminé |
| + | Comparaison mois précédent | ✅ Terminé |
| + | Optimisation mobile | ✅ Terminé |
| + | Déploiement GitHub Pages | ✅ Terminé |
| + | Prime (répartition % par destination) | ✅ Terminé |
| + | Abonnements (liste dynamique) | ✅ Terminé |
| + | Objectif d'épargne long terme + estimation | ✅ Terminé |
| + | Vérification end-to-end sur le site en ligne | ✅ PASS |
| + | Section Dette dédiée (solde restant + remboursement ponctuel) | ✅ Terminé |
| + | Répartition du reste à vivre (dispatch Sous de côté / Dette) | ✅ Terminé |
| + | Suppression Objectif d'épargne mensuelle (Taux d'épargne, barre épargne) | ✅ Terminé |
| + | Skill `/propose` (plan structuré + "go" avant implémentation) | ✅ Terminé |
| + | Authentification Supabase (email + mot de passe, sync cloud, cache offline) | ✅ Terminé |
| + | Jour de réinitialisation configurable (1–28) | ✅ Terminé |
| + | Objectifs d'épargne multiples avec priorité et distribution en cascade | ✅ Terminé |
| + | Conseils intégrés sous la légende du graphique | ✅ Terminé |
| + | Redesign 3 colonnes + design raffiné (validé) | ✅ Terminé |
| + | Adaptation complète couleurs mode sombre/clair (variables CSS) | ✅ Terminé |
| + | Accordéon déroulant Abonnements + Dette (grid-template-rows) | ✅ Terminé |
| + | Réinitialisation sélective (salaire + prime uniquement) | ✅ Terminé |
| + | Champ Essence dans les charges fixes | ✅ Terminé |
| + | Suppression remboursement mensuel dette | ✅ Terminé |
| + | Charges ponctuelles (impact sur Reste à vivre) | ✅ Terminé |
| + | Fix sync Supabase (saved_at + appInitialized) | ✅ Terminé |
| + | Audit approfondi + corrections critiques | ✅ Terminé |
| + | Ping quotidien Supabase (GitHub Actions) | ✅ Terminé |
| + | Carte Trading (gains des comptes + dispatch) | ✅ Terminé |
| + | Report des charges fixes au changement de mois | ✅ Terminé |

### 2026-06-25 (suite) — Légende remboursements + correction ponctuelle

- [x] **Segment "Remboursements" dans le graphique** : nouveau segment rouge (#dc2626) pour `chargesPonctuelles` ; filtre de légende Chart.js (segments à 0 € masqués)
- [x] **Couleur "Autres" changée** : #f43f5e (rouge-rosé) → #14b8a6 (teal) pour différencier de "Remboursements" (rouge)
- [x] **Affichage "Remboursé ce mois"** dans la carte Dette (rouge, id `rembourseCeMoisDisplay`)
- [x] **Section "Corriger un remboursement"** : bouton Annuler réduit `chargesPonctuelles` (récupère le montant dans le Reste à vivre) et restaure `detteRestante` ; si le champ est vide, annule la totalité
- [x] **Cache-buster** : `app.js?v=13` / `style.css?v=4`

### 2026-06-25 — Refonte dette + charges ponctuelles + audit

- [x] **Suppression du champ "Remboursement mensuel" de la carte Dette** : devenu inutile, retiré de ids, el, compute(), totalCharges, graphique, conseils
- [x] **Nouveau champ caché `chargesPonctuelles`** : accumule ce mois les remboursements ponctuels de dette et les répartitions appliquées, déduit du Reste à vivre (`resteAVivre = salaire − totalCharges − chargesPonctuelles`)
- [x] **Fix persistance Supabase** : timestamp `saved_at: Date.now()` ajouté dans `save()` + comparaison `>=` dans `loadFromCloud()` pour éviter l'écrasement par de vieilles données cloud (y compris anciennes entrées sans saved_at)
- [x] **Fix double-init Supabase** : guard `appInitialized` empêche `SIGNED_IN` de réinitialiser l'app en cours de session
- [x] **Audit approfondi (8 angles)** + corrections issues critiques :
  - `chargesPonctuelles` ajouté à `RESET_IDS` (reset manuel l'effaçait pas → alerte fausse)
  - `catch {}` vide dans `loadFromCloud` corrigé (fallthrough sur écrasement local si parse error)
  - Input `type=number display:none` → `type=hidden` (hors flux de grille CSS)
  - CLAUDE.md mis à jour (formules dette/essence/chargesPonctuelles)
- [x] **Cache-buster** : `app.js?v=11`

### 2026-06-24 — Champ Essence

- [x] **Nouveau champ "Essence (€)"** : ajouté dans les charges fixes (entre Assurance et Factures), intégré au calcul du Total charges, visible dans le graphique Chart.js (couleur orange `#f97316`), sauvegardé/restauré via localStorage et Supabase, conservé au reset mensuel comme les autres charges fixes
- [x] **Cache-buster** : `style.css?v=3` + `app.js?v=7`

### 2026-06-23 — Thème, accordéon, reset sélectif

- [x] **Adaptation complète des couleurs au mode sombre/clair** : toutes les couleurs codées en dur remplacées par des variables CSS (`--color-placeholder`, `--color-alert-border`, `--color-focus-ring`, `--color-primary-glow`, `--color-conseil-warning/info/success-text`, `--color-btn-add-hover`) avec valeurs distinctes pour `:root` (clair) et `[data-theme="dark"]` (sombre) ; transitions douces 0.25s ajoutées sur body, cartes et inputs
- [x] **Accordéon déroulant sur les cartes Abonnements et Dette** : clic sur le titre pour replier/déplier ; chevron animé (rotation −90°) ; animation via `grid-template-rows: 1fr → 0fr` ; état collapsed persisté en localStorage (`budgetCollapse`) ; carte entièrement compacte au repli (gap et padding-bottom supprimés via `.collapsible-section.collapsed`)
- [x] **Réinitialisation mensuelle sélective** : le bouton reset n'efface plus les charges fixes (loyer, nourriture, assurance, factures, autres, remboursement mensuel) ; seuls salaire, prime et ses champs de répartition, et les % dispatch sont remis à zéro
- [x] **Cache-buster** : `style.css?v=2` + `app.js?v=6` pour forcer le rechargement sur GitHub Pages

### 2026-06-22 (suite) — Comptes Supabase, objectifs multiples, redesign
- [x] **Authentification Supabase** : écran login/signup (email + mot de passe) avant l'app ; table `budget_data` Postgres + Row Level Security par `user_id` ; localStorage conservé comme cache offline ; migration automatique des données locales au premier login ; client nommé `_sb` pour éviter le conflit avec l'export CDN `window.supabase`
- [x] **Jour de réinitialisation configurable** : l'utilisateur choisit le jour du mois (1–28) auquel le mois se réinitialise ; clé de période `YYYY-MM-DD` remplace l'ancienne clé `YYYY-MM` ; compatibilité ascendante assurée
- [x] **Carte Mon budget reorganisée** : Reste à vivre en premier, Total charges en second ; Dette restante ajoutée à côté de Sous de côté
- [x] **Objectifs d'épargne multiples** : remplace l'objectif unique par une liste ordonnée par priorité ; chaque objectif a un nom + montant cible + boutons ↑/↓/× ; distribution des Sous de côté en cascade par ordre de priorité ; barre de progression + estimation en mois par objectif ; migration automatique de l'ancien format `{ nom, montant }` → tableau ; bug fix saisie montant sans perte de focus (séparation `renderGoals` / `updateGoalProgress`)
- [x] **Conseils déplacés** dans la carte "Mon budget", sous la légende du graphique Chart.js
- [x] **Redesign complet** : grille 3 colonnes desktop (Mes données | Mon budget | Objectifs, puis Abonnements | Dette | Prime, puis Répartition pleine largeur) ; tablette 2 colonnes ; mobile 1 colonne ; boutons Appliquer en violet plein + ombre ; valeurs monétaires plus grandes/grasses ; labels uppercase ; ombres douces ; barre de progression en dégradé ; redesign validé par l'utilisateur

---

---

## Décisions techniques

- **Stack** : HTML5 + CSS + JavaScript vanilla + Chart.js
- **Stockage** : sessionStorage (pas de backend en v1.0)
- **Pas de framework** : SPA légère, sans build tool

---

## Résultats recette finale (2026-06-18) — 33/33 PASS

| Test | Résultat |
|------|----------|
| 9 champs présents | ✅ |
| Formules de calcul (1 770 €, 430 €, 12.0 %) | ✅ |
| Alerte solde négatif | ✅ Visible en rouge |
| Graphique Chart.js (8 segments) | ✅ |
| Barre de progression épargne | ✅ |
| Sous de côté affiché | ✅ |
| localStorage sauvegarde/restauration | ✅ |
| Reset mensuel auto + report sous de côté | ✅ |
| Section comparaison mois précédent | ✅ |
| Mobile — inputs touch, bouton pleine largeur | ✅ |
| Aucune erreur console | ✅ |

## Résultats recette — Prime / Abonnements / Objectif d'épargne (2026-06-21)

| Test | Résultat |
|------|----------|
| Total charges inclut les abonnements | ✅ |
| Capacité d'épargne = Salaire − Total charges | ✅ |
| Répartition prime 100 % → pas d'avertissement | ✅ |
| Répartition prime ≠ 100 % → avertissement visible | ✅ |
| Estimation objectif (mois restants) | ✅ |
| Graphique Chart.js — 9 catégories dont Abonnements | ✅ |
| Alerte solde négatif toujours fonctionnelle | ✅ |
| Reset mensuel : Abonnements + Objectif persistent | ✅ |
| Persistance localStorage après reload | ✅ |
| Rejoué à l'identique sur le site en ligne | ✅ |
| Aucune erreur console | ✅ |

## Résultats recette — Section Dette dédiée (2026-06-22)

| Test | Résultat |
|------|----------|
| Un seul champ #dette (pas de doublon après déplacement) | ✅ |
| Total charges inchangé après déplacement du champ dette | ✅ |
| Dette restante affichée correctement | ✅ |
| Remboursement ponctuel réduit la dette restante et vide son champ | ✅ |
| Dette restante persiste après reload (localStorage) | ✅ |
| Remboursement mensuel fixe persiste après reload | ✅ |
| Aucune erreur console | ✅ |

## Résultats recette — Répartition reste à vivre / Cumul épargne (2026-06-22)

| Test | Résultat |
|------|----------|
| Reste à vivre disponible affiché correctement dans le dispatch | ✅ |
| Montants → Sous de côté / → Dette calculés selon les % | ✅ |
| Avertissement si répartition ≠ 100 % | ✅ |
| Application : Sous de côté augmenté, Dette restante réduite | ✅ |
| Champs % vidés après application | ✅ |
| Persistance après reload | ✅ |
| Reset mensuel : épargne mensuelle ajoutée à Sous de côté avant report | ✅ |
| Dette restante inchangée par le reset (hors action explicite) | ✅ |
| Aucune erreur console | ✅ |

## Résultats recette — Suppression Objectif d'épargne mensuelle (2026-06-22)

| Test | Résultat |
|------|----------|
| Champs #epargne, #tauxEpargne, #progressFill, #cmp-tauxEpargne absents du DOM | ✅ |
| Reste à vivre = Salaire − Total charges (sans épargne) | ✅ |
| Capacité d'épargne (objectif long terme) toujours correcte | ✅ |
| Dispatch reste à vivre toujours fonctionnel après le changement de formule | ✅ |
| Reset mensuel : Sous de côté / Dette restante toujours préservés correctement | ✅ |
| Persistance après reload | ✅ |
| Aucune erreur console | ✅ |

## Évolutions futures (hors v1.0)

- Historique multi-mois
- Sources de revenus multiples
- Dépenses variables
- Export CSV / Excel / PDF
- Synchronisation bancaire
- Amélioration du mode sombre/clair (transitions, palette affinée, préférence système `prefers-color-scheme`)

> Comptes utilisateurs : déplacé vers "Fonctionnalités planifiées" ci-dessus — en cours de mise en place (Supabase).

## Dépôt GitHub

https://github.com/mateocaestecker2022-arch/budget-spa

## Application en ligne

https://mateocaestecker2022-arch.github.io/budget-spa/
