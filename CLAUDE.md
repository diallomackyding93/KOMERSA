# CLAUDE.md — KOMERSA (base officielle)

> Instructions pour Claude Code. **Ce projet (`komersa-app`) est la base officielle KOMERSA.**
> L'ancien `CommerceDesk_Design` (stack Python/FastAPI/pytest) est **archivé** dans `../_archive/`
> et ne doit plus servir de référence. Toute info parlant de Python, FastAPI ou « 429 tests pytest »
> concerne l'ancien projet, **pas** celui-ci.

---

## Projet

POS **local-first** pour PME d'Afrique de l'Ouest francophone. Monnaie GNF. Paiements espèces,
Mobile Money (Orange/MTN), crédit client. Objectif : logiciel **commercialisable**,
multi-commerce / multi-utilisateur, **base vierge** (aucune donnée de démo).

## Stack réelle

| Couche | Tech |
|---|---|
| Desktop | Tauri 1.x (WebView2) |
| Backend / cœur métier | **Rust** (`src-tauri/src/`), `rusqlite`, commandes `#[tauri::command]` |
| Base | **SQLite** dans `%AppData%\com.komersa.app\komersa.db` |
| Frontend | React 18 + TypeScript + Vite (`src/`) |
| Polices | embarquées via `@fontsource` (offline) : Manrope, JetBrains Mono, Playfair Display |

Pas de Python, pas de pytest, pas de FastAPI dans ce projet.

## Discipline de livraison

1. **Vert obligatoire avant livraison** : `npx tsc --noEmit` (frontend) **et** `cargo check`
   dans `src-tauri/` (backend). Toute modif Rust exige de relancer `npx tauri dev` (pas de
   hot-reload backend).
2. **Base vierge** : aucune donnée de démo dans les migrations (produits/clients/comptes pré-créés interdits).
3. **Offline-first** : aucun CDN ni webfont externe ; tout est embarqué localement.
4. **Français** dans le code, les commentaires et les livrables.
5. **Rien de décoratif** : un contrôle/bouton qui n'agit pas → on le branche ou on le retire.
6. Ne jamais versionner/livrer `node_modules/`, `dist/`, `src-tauri/target/`.

## Style de travail attendu

Direct, technique, lean, sans flatterie. Prévenir des risques **avant** de s'engager sur un
chantier. Reconnaître les erreurs honnêtement. Pas de bullets ni de bold sur les refus/avertissements
(prose). Agir sur les specs claires sans re-questionner. Livrer par petits incréments testables.

## Architecture & règles métier (déjà en place)

- **Permissions** : `src-tauri/src/permissions/mod.rs` — `check` / `check_any` / `allowed`,
  override explicite > modèle de rôle. Appliquées **côté Rust** (pas seulement à l'écran).
  Le statut du membership est revalidé à chaque `check` (un compte suspendu perd l'accès tout de suite).
- **Navigation filtrée par droit** côté front : `src/lib/access.ts` (`SCREEN_PERMS`, `canAccessScreen`).
  Les permissions sont rechargées au focus + toutes les 45 s.
- **Caisse par vendeur** : chaque utilisateur a SA caisse ; on ne clôture que la sienne ;
  supervision en lecture via `VoirRapports`. Voir `commands/cash.rs`, `commands/sales.rs`.
- **Intégrité argent/stock** : `ensure_balance` (jamais de solde de trésorerie négatif),
  garde de stock à la vente (jamais de stock négatif), clé d'idempotence sur les ventes.
- **Migrations incrémentales** par `schema_version` : `src-tauri/src/db/migrations.rs`.

## Fichiers importants

- `src-tauri/src/main.rs` — enregistrement des commandes Tauri
- `src-tauri/src/commands/` — cœur métier (sales, cash, treasury, purchases, clients, reports, alerts, admin, auth, photos…)
- `src-tauri/src/permissions/mod.rs` — permissions
- `src-tauri/src/db/migrations.rs` — schéma SQLite
- `src/App.tsx` — shell, session, verrouillage, refresh permissions
- `src/lib/api.ts` — pont `invoke()` vers le backend
- `src/lib/access.ts` — permissions → navigation
- `src/views/` — écrans ; `src/styles/app.css` + `maquette.css` — styles

## Limites connues (à traiter)

- **Aucun test automatisé** dans ce projet (ni Rust ni front). Validation = tests manuels en réel.
- Résidus sécurité signalés : journal d'audit des actions sensibles (à faire), blocage de
  l'auto-escalade de droits (un détenteur de « Gérer les utilisateurs » peut modifier son propre
  rôle/permissions), quelques commandes de lecture encore non gardées.
- Dépendances `@fontsource/ibm-plex-*` dans `package.json` désormais inutilisées (à retirer).

## Phase 2 (non incluse)

Synchronisation cloud (Supabase), activation/licence en ligne, planification & modèles de
rapports, regroupement jour/semaine/mois, journal d'audit complet.
