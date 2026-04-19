# prompts.learn

**Apprends le prompt engineering par la pratique.**

Application interactive basée sur le dataset open-source [prompts.chat](https://github.com/f/prompts.chat). Ne te contente pas de copier — décortique, modifie, teste, comprends.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FYOUR_USERNAME%2Fprompts-learn)

---

## Features

- 📚 **Bibliothèque** — 50+ prompts indexés, recherche fuzzy (Fuse.js), filtres par catégorie, longueur et audience.
- 🔬 **Anatomy View** — découpage structurel de chaque prompt en rôle / contexte / tâche / format / exemples / contrainte, avec couleurs et tooltips.
- 🧪 **Remix Lab** — édition live, détection automatique des variables `{{var}}` et `[var]`, diff vs original, copy/ouverture vers ChatGPT et Claude.
- 🎓 **5 leçons guidées** — exercices validés côté client, hints progressifs, progression stockée en localStorage.
- ⚖️ **Comparer** — deux prompts côte à côte, diff mot-à-mot + anatomies comparées.

## Stack

- **Next.js 14** (App Router) + TypeScript strict
- **Tailwind CSS** + composants shadcn inlinés (Radix UI)
- **Zustand** (+ persist) pour l'état et la progression
- **Fuse.js** pour la recherche fuzzy
- **PapaParse + Zod** pour l'ingestion et la validation des données
- **diff** pour le diff mot-à-mot

## Architecture

```
prompts-learn/
├── scripts/
│   ├── fetch-prompts.ts          # sync depuis github.com/f/prompts.chat (local)
│   └── seed-prompts.mjs          # génère un JSON de base (offline)
├── src/
│   ├── app/                      # pages Next.js App Router
│   │   ├── page.tsx              # accueil
│   │   ├── browse/               # bibliothèque + filtres
│   │   ├── prompt/[slug]/        # détail + anatomy + lab
│   │   ├── lab/                  # remix hub
│   │   ├── compare/              # diff deux prompts
│   │   └── learn/[lessonId]/     # leçons guidées
│   ├── components/
│   │   ├── ui/                   # primitives shadcn-style
│   │   ├── AnatomyView.tsx       # visualisation segmentée
│   │   ├── RemixLab.tsx          # éditeur + variables + diff
│   │   ├── DiffViewer.tsx        # diff mot-à-mot
│   │   ├── LessonExerciseForm.tsx
│   │   └── ...
│   ├── data/
│   │   ├── prompts.json          # dataset committé (zéro appel réseau au build)
│   │   ├── annotations.json      # overrides manuels de l'anatomy (hybride)
│   │   └── lessons.json          # contenu pédagogique
│   ├── lib/
│   │   ├── parse-prompt.ts       # parser heuristique + extraction de variables
│   │   ├── search.ts             # Fuse.js + filtres combinés
│   │   ├── store.ts              # Zustand avec persist localStorage
│   │   └── validators.ts         # validation des exercices
│   └── types/prompt.ts           # schémas Zod + types TypeScript
└── .github/workflows/sync-prompts.yml   # rafraîchit le dataset chaque semaine
```

## Décisions d'architecture

**Pourquoi le dataset est commité** et non fetché au build :

- Le build Vercel ne touche jamais le réseau — **zéro risque de deploy cassé** si GitHub est down.
- Cold start edge plus rapide (pas de fetch + parse CSV au boot).
- Les diffs Git montrent clairement quand le dataset change.
- Le workflow GitHub Actions rafraîchit le JSON chaque semaine via PR automatique.

**Pourquoi des annotations optionnelles** (`src/data/annotations.json`) :

Le parser heuristique segmente correctement ~85% des prompts, mais certains cas tordus méritent un override manuel. Le script `fetch-prompts.ts` merge automatiquement les annotations lors du sync, et le heuristique sert de fallback.

**Pourquoi localStorage only** :

Pas de backend = pas de base à maintenir, pas d'auth à gérer, un déploiement statique sur Vercel qui tient sur le tier gratuit. Les données "utilisateur" (progression, historique, favoris) sont par nature personnelles — inutile de les synchroniser ailleurs.

## Développement

```bash
npm install
npm run dev           # → http://localhost:3000
npm run typecheck     # tsc --noEmit
npm run lint
npm run build         # build de production
```

## Rafraîchir les prompts

```bash
npm run sync-prompts
```

Pull la dernière version de `prompts.csv` depuis github.com/f/prompts.chat, parse, valide avec Zod, enrichit (catégorie, segments, tags), et écrit `src/data/prompts.json`. À commiter ensuite.

## Déployer sur Vercel

1. Clique sur le bouton **Deploy with Vercel** tout en haut.
2. Autorise Vercel à forker le repo.
3. Vercel détecte Next.js 14 automatiquement — zéro config.
4. Le deploy prend < 2 minutes.

Aucune variable d'environnement requise. Pas de base de données.

## Licence

Code : MIT. Prompts : CC0-1.0 (depuis prompts.chat).

## Crédits

Construit sur le dataset [prompts.chat](https://github.com/f/prompts.chat) de [@fatihkadirakin](https://github.com/f) et collaborateurs.
