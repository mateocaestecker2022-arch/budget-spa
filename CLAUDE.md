# Gestionnaire de Budget Personnel — CLAUDE.md

## Vue d'ensemble
Application web monopage (SPA) de suivi budgétaire mensuel, en JavaScript vanilla, avec comptes utilisateurs et synchronisation multi-appareils via Supabase.

- **En ligne** : https://mateocaestecker2022-arch.github.io/budget-spa/ (GitHub Pages, déployé automatiquement à chaque push sur `master`)
- **Dépôt** : https://github.com/mateocaestecker2022-arch/budget-spa

## Stack technique
| Composant | Technologie |
|---|---|
| Structure | HTML5 |
| Logique | JavaScript vanilla |
| Graphiques | Chart.js (CDN jsdelivr) |
| Comptes + synchro | Supabase (supabase-js v2, CDN jsdelivr) — projet `pgocmfqnatzsxyihkjra`, offre gratuite |
| Stockage local | localStorage (navigateur) |
| Hébergement | GitHub Pages |
| Tests | Playwright (`node_modules/playwright`) |

## Comptes et stockage
- Écran de connexion / création de compte (email + mot de passe, Supabase Auth) avant l'accès à l'app ; bouton Déconnexion dans le header (vide les données affichées).
- Chaque clé localStorage synchronisée est aussi upsertée dans la table Supabase `budget_data` (`user_id`, `key`, `value`, `updated_at`, conflit sur `user_id,key`) :
  `budgetData` (mois en cours), `budgetHistory` (mois archivés), `budgetSubscriptions`, `budgetInvestments`, `budgetGoal`, `budgetResetDay`.
- Non synchronisées (préférences locales) : `budgetTheme`, `budgetCollapse`.
- À la connexion (`loadFromCloud`) : pour `budgetData`, la version la plus récente (`saved_at`) gagne ; si le compte n'a aucune donnée en ligne, les données locales sont migrées vers le cloud.
- Dans `app.js`, seule la clé **publishable** Supabase est présente (normal, protégée par RLS). Ne jamais y mettre la clé `service_role`.

> ⚠️ **Supabase gratuit se met en pause après ~1 semaine sans activité** → l'API répond HTTP 521 et plus personne ne peut se connecter. Si la connexion ne marche plus, tester d'abord `https://pgocmfqnatzsxyihkjra.supabase.co/auth/v1/health` ; en cas de 521, relancer le projet depuis le dashboard Supabase (Restore project).

## Règles de calcul (impératives)
```
Total charges        = Loyer + Nourriture + Assurance + Essence + Factures + Autres + Abonnements
Gagné ce mois        = somme des gains de la carte Trading (hors budget salaire : ni charge, ni revenu)
Total gagné          = Déjà gagné + Gagné ce mois
Charges ponctuelles  = cumul mensuel des remboursements de dette (ponctuels + part Dette des répartitions appliquées)
Mis de côté ce mois  = cumul mensuel de la part Sous de côté des répartitions appliquées
Reste à vivre        = Salaire − Total charges − Charges ponctuelles − Mis de côté ce mois
Capacité d'épargne   = Salaire − Total charges
Alerte               = si Reste à vivre < 0
```

> Ne jamais mélanger Charges ponctuelles et Mis de côté : « Annuler un remboursement » renvoie Charges ponctuelles dans Dette restante.

## Fonctionnalités
| Section | Rôle |
|---|---|
| Mes données | Salaire net + charges fixes (loyer, nourriture, assurance, essence, factures, autres) |
| Mon budget | Total charges, reste à vivre, alerte si négatif, graphique de répartition (Chart.js) |
| Objectifs d'épargne | Plusieurs objectifs long terme (nom + cible), progression à partir de Sous de côté, temps restant estimé via la Capacité d'épargne |
| Abonnements | Liste dynamique (nom + montant), total inclus dans Total charges |
| Trading | Liste des comptes de trade (nom + gain du mois, clé `budgetInvestments`) ; « Gagné ce mois » = somme, hors budget salaire (ni Total charges ni Reste à vivre) ; **dispatch du gain** en € entre Capital perso / De côté / Bourse / Voyage, bouton Appliquer (De côté → Sous de côté, les 3 autres → cumuls persistants), dispatch possible en plusieurs fois, jamais au-delà de « Reste à dispatcher » = Gagné ce mois − déjà dispatché (`gainDispatche`) ; « Déjà gagné » (cumul persistant, id `dejaInvesti`) + « Total gagné » |
| Dette | Dette restante (persistante), remboursement ponctuel, « Remboursé ce mois », correction / annulation d'un remboursement |
| Prime | Montant ponctuel réparti en € entre Épargne / Sous de côté / Reste à vivre / Dette, bouton Appliquer |
| Répartition du reste à vivre | Répartition en % entre Sous de côté et Dette, bouton Appliquer, « Mis de côté ce mois » |
| Comparaison | Mois en cours vs mois archivé précédent (total charges, reste à vivre, sous de côté) |
| Conseils | Suggestions par règles (loyer > 33 %, matelas < 3 mois, dette, abonnements > 10 %, etc.) |
| Divers | Jour de début de période configurable (1–28), thème sombre/clair, sections repliables |

## Période et réinitialisation
- La période budgétaire démarre au jour `resetDay` (1 à 28) ; clé de période `YYYY-MM-DD`.
- Au changement de période, le mois est archivé dans `budgetHistory` ; Sous de côté, Dette restante et cumuls Capital perso / Bourse / Voyage sont reportés, Gagné ce mois s'ajoute à Déjà gagné ; comme au reset manuel, seuls les champs de `RESET_IDS` sont remis à zéro, tout le reste (dont les charges fixes) est reporté.
- Champs remis à zéro (`RESET_IDS`) : salaire, prime et sa répartition, % de répartition, `chargesPonctuelles`, `misDeCoteMois`, dispatch du gain (`tradeMontant*`) et `gainDispatche`.
- Persistent indépendamment du reset : Sous de côté, Dette restante, Déjà gagné, cumuls Capital perso / Bourse / Voyage, Abonnements, Comptes de trade (carte Trading), Objectifs d'épargne.

## Exigences non fonctionnelles
- Recalcul instantané < 100 ms à chaque saisie
- Saisie complète en < 2 minutes sans formation
- Responsive desktop + mobile (aucun débordement horizontal à 375 px)
- Accessibilité : contrastes suffisants, navigation clavier
- Compatibilité : Chrome, Firefox, Safari, Edge récents

## Hors périmètre (évolutions futures)
- Sources de revenus multiples
- Dépenses variables
- Export CSV / Excel / PDF
- Synchronisation bancaire

## Structure de fichiers
```
budget-spa/
├── index.html       # Structure, layout, écran de connexion
├── style.css        # Styles, thème sombre, responsive
├── app.js           # Logique, calculs, Chart.js, localStorage, auth + synchro Supabase
├── CHECKPOINT.md    # Journal de progression (à mettre à jour à chaque session)
├── skills/          # Skills du projet : audit, impact, propose
└── package.json     # Dépendance de test : playwright
```

## Règles de travail
- **Changement non trivial** : suivre `skills/propose.md` — présenter un plan et attendre le « go » explicite de l'utilisateur avant d'implémenter.
- **Cache-buster** : incrémenter `app.js?v=N` (et `style.css?v=N` si modifié) dans `index.html` à chaque changement, sinon les navigateurs gardent l'ancienne version.
- **Tests** : Playwright en local, puis sur le site en ligne après déploiement. Pour tester sans créer de compte, intercepter le script `supabase-js` et le remplacer par un faux client qui émet `INITIAL_SESSION` avec un utilisateur.
- Après chaque session : mettre à jour `CHECKPOINT.md`.

## Critères de recette
- Les indicateurs se mettent à jour instantanément à chaque modification
- Le reste à vivre correspond exactement à la formule définie
- L'alerte s'affiche quand le solde est négatif
- Le graphique reflète fidèlement la répartition saisie
- Les données se retrouvent après rechargement et sur un autre appareil connecté au même compte
- Affichage correct sur mobile et desktop, aucune erreur console
