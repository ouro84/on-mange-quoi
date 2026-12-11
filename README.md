<p align="center">
  <img src="docs/assets/logo.svg" alt="On mange quoi ?" width="96">
</p>

<p align="center">
  <a href="https://github.com/ouro84/on-mange-quoi/actions/workflows/ci.yml"><img src="https://github.com/ouro84/on-mange-quoi/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/licence-PolyForm%20Noncommercial-blue" alt="Licence PolyForm Noncommercial 1.0.0"></a>
  <img src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
</p>

# On mange quoi ?

La question du soir a enfin sa réponse. On mange quoi ? génère le planning de repas de ta semaine à partir de recettes et en déduit la liste de courses, partagée en temps réel avec les autres membres de ton foyer.

C'est une webapp conçue d'abord pour le téléphone, installable sur l'écran d'accueil. Elle s'adresse à celles et ceux qui cuisinent à la maison et ne veulent plus planifier leurs repas à la main. Le projet est personnel, maintenu par une seule personne, et en ligne sur <https://webapp-repas.vercel.app>.

<p align="center">
  <img src="docs/assets/screenshot-desktop.png" alt="Écran d'accueil sur ordinateur : trois repas proposés (pâtes au pesto, curry de légumes, saumon rôti) et le bouton « Générer mon planning »" height="340">
  <img src="docs/assets/screenshot-mobile.png" alt="Le même écran d'accueil sur téléphone, avec les mêmes trois repas et le bouton « Générer mon planning »" height="340">
</p>

## Ce que fait l'app

- Planning de la semaine, ou d'un cycle de courses : un déjeuner et un dîner par jour, choisis selon la durée de préparation des recettes (rapide, normal, long), avec des biais pour le végétarien, la saison, la variété d'une semaine à l'autre et tes recettes favorites ou à éviter.
- Remplacement d'un repas, au hasard ou par une recette de ton choix, et désactivation d'un créneau si tu ne cuisines pas ce repas.
- Liste de courses déduite du planning, regroupée par rayon, avec les ingrédients de fond de placard à part. Tu peux y ajouter des articles à la main.
- La liste suit ton cycle de courses, c'est-à-dire la fenêtre de jours entre deux virées, ancrée sur ton jour de courses habituel.
- Les coches de la liste se synchronisent en temps réel entre les membres du foyer. Une alerte te prévient quand quelqu'un modifie le planning pendant que tu es en magasin.
- Une page « Ce soir » qui affiche la recette du prochain repas en grand, avec des ingrédients à cocher, et garde l'écran allumé pendant la lecture.
- Un catalogue de recettes fourni, tes propres recettes avec leurs étapes de préparation, et des marqueurs favorite ou à éviter.
- Un foyer partagé par code d'invitation (lien, QR ou partage natif). Tous les membres ont les mêmes droits.
- Un serveur MCP pour consulter et modifier le planning et la liste depuis un assistant IA (voir [Intégrations](#intégrations)).
- Une aide en ligne (`/aide`) qui détaille chaque fonction.

## Utiliser l'app

Tout le monde peut créer un compte gratuitement sur <https://webapp-repas.vercel.app>, avec une adresse email et un mot de passe ou avec Google. Aucune invitation n'est nécessaire : le lien d'invitation sert seulement à rejoindre le foyer de quelqu'un.

Pour l'installer comme une application, ajoute-la à l'écran d'accueil de ton téléphone (sur iPhone, depuis Safari) ou installe-la depuis Chrome ou Edge sur ordinateur. Le pas-à-pas est dans l'aide (`content/aide/installer-pwa.md`). Tu peux supprimer ton compte et tes données depuis ton profil.

## Stack

- [Next.js 16](https://nextjs.org) (App Router) + React 19, TypeScript strict
- [Supabase](https://supabase.com) : Postgres, Auth, Realtime, RLS
- Tailwind CSS v4
- Vercel (hébergement), Sentry (erreurs), Upstash Redis (rate-limit)
- Vitest (unitaires) et Playwright (e2e)

Versions exactes : `package.json`. Décisions d'architecture et structure des dossiers : [ADR.md](./ADR.md).

## Démarrer en local

Il te faut Node 22 et un projet Supabase. Le schéma de la base vient des fichiers de `supabase/migrations/` : la CI les applique avec `supabase db push`, et le CLI `supabase` fait partie des dépendances de dev.

1. Installe les dépendances : `npm ci`
2. Copie `.env.example` en `.env.local`.
3. Renseigne au minimum `NEXT_PUBLIC_SUPABASE_URL` et `NEXT_PUBLIC_SUPABASE_ANON_KEY` (dashboard Supabase → Settings → API). Les autres variables, commentées dans `.env.example`, ne servent qu'aux fonctions qu'elles nomment (monitoring, doc `/aide`, suppression de compte, rate-limit).
4. Lance le serveur : `npm run dev`, puis ouvre <http://localhost:3000>.

> Attention : sur le poste de l'auteur, `.env.local` pointe la base de production. Ne lance jamais `npm run test:e2e` en local : il écrirait dans la base que vise `.env.local`. Les e2e locaux passent par `npm run test:e2e:staging`, qui vise le projet Supabase de staging de l'auteur (ses références sont écrites en dur dans `scripts/e2e-staging.mjs`) : sur ta propre instance, il ne te sert pas tel quel.

Sous Windows avec un antivirus qui intercepte le TLS (Avast), voir la section « Environnement de dev » de [CLAUDE.md](./CLAUDE.md).

## Commandes essentielles

| Commande | Usage |
|----------|-------|
| `npm run dev` | Serveur de développement |
| `npm run lint` | ESLint |
| `npm run test:run` | Tests unitaires Vitest en un passage |
| `npm run test:e2e:staging -- [specs]` | Tests e2e Playwright contre l'environnement de staging |

Les autres commandes et scripts (requêtes SQL distantes, doc `/aide`, génération du catalogue) sont listés dans [CLAUDE.md](./CLAUDE.md).

## Intégrations

- Serveur MCP (`/api/mcp`, OAuth 2.1) : expose le planning et la liste de courses à un assistant IA, qui peut les lire et les modifier une fois que tu l'as autorisé. Voir [`.claude/rules/mcp.md`](./.claude/rules/mcp.md), et pour l'utilisateur l'article d'aide [`content/aide/connecter-assistant-ia.md`](./content/aide/connecter-assistant-ia.md).
- Exécuteur de panier Chronodrive (`integrations/chronodrive-mcp/`) : remplit un panier drive à partir de la liste de courses, sans jamais passer commande. Il ne tourne pas dans l'app mais chez l'utilisateur, sur un serveur personnel, et c'est une intégration personnelle de l'auteur. Voir [`integrations/chronodrive-mcp/README.md`](./integrations/chronodrive-mcp/README.md) et [`.claude/rules/chronodrive.md`](./.claude/rules/chronodrive.md).

## Documentation

| Fichier | Contenu |
|---------|---------|
| [SPECS_FONCTIONNELLES.md](./SPECS_FONCTIONNELLES.md) | Périmètre, user stories `US-xx`, règles métier `RG-xx`, modèle de données. Source de vérité produit. |
| [ADR.md](./ADR.md) | Décisions de stack, structure de dossiers, environnements, sécurité. |
| [PRODUCT.md](./PRODUCT.md) / [DESIGN.md](./DESIGN.md) | Ton, principes produit, tokens visuels. |
| [CHANGELOG.md](./CHANGELOG.md) | Historique des versions (Keep a Changelog). |
| [RAPPORT_AUDIT_SECURITE.md](./RAPPORT_AUDIT_SECURITE.md) | Rapport d'audit de sécurité et dettes relevées. |
| [CLAUDE.md](./CLAUDE.md) / [AGENTS.md](./AGENTS.md) | Conventions, workflow Git, commandes, environnement. Écrits pour les agents IA qui travaillent sur le dépôt, mais lisibles par tout contributeur. |
| [.claude/rules/](./.claude/rules/) | Pièges et décisions non évidentes, un fichier par sous-système. |
| [content/aide/](./content/aide/) | L'aide utilisateur affichée dans l'app (`/aide`). |

## Avertissement

On mange quoi ? est un projet personnel, proposé en l'état, sans garantie de disponibilité (voir les conditions générales d'utilisation de l'app).

Le projet n'a aucun lien avec Chronodrive. L'exécuteur de panier utilise les identifiants de l'utilisateur sur son propre serveur : l'app ne les stocke jamais et n'appelle jamais l'enseigne. Les marques citées appartiennent à leurs propriétaires.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE.md) : tu peux utiliser, modifier et partager le code à des fins non commerciales. Toute utilisation commerciale est interdite.
