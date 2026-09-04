# Contribuer et CI

🌐 [English](Contributing-and-CI) · [فارسی](Contributing-and-CI-fa) · **Français** · [العربية](Contributing-and-CI-ar)

La version faisant autorité et toujours à jour de cette page est
[`CONTRIBUTING.md`](https://github.com/omjavaheri/Simurgh-OS/blob/main/CONTRIBUTING.md)
à la racine du dépôt — en cas de divergence entre les deux, ce fichier
l'emporte. Cette page résume le flux et explique ce que fait chaque
élément d'automatisation et pourquoi.

## Le flux, de bout en bout

```mermaid
flowchart LR
    A[Ouvrir une Issue] -->|label : bug/enhancement/hotfix| B["Branche créée automatiquement\n(fix/ feature/ hotfix/ + n° issue)"]
    B --> C[Pousser des commits sur la branche]
    C --> D[Ouvrir une PR vers main]
    D --> E["CI s'exécute : build+test hôte,\nmatrice cross-build, tests de démarrage QEMU"]
    E --> F["Revue + approbation du propriétaire\nrequise via CODEOWNERS"]
    F --> G[Fusion]
    G --> H["Branche supprimée automatiquement"]
    G --> I["Le workflow de release tague\n+ publie vX.Y.Z"]
```

**Aucune étape n'est contournable par conception.** `main` est protégée par
une règle de branche avec « Include administrators » activé — personne, pas
même le propriétaire du dépôt, ne pousse jamais directement dessus.

## Démarrer un travail

Ouvrez une Issue GitHub et étiquetez-la :

| Label | Pour | Préfixe de branche |
|---|---|---|
| `enhancement` / `feature` | une nouvelle capacité ou un élément de sous-système | `feature/` |
| `bug` / `fix` | une correction de bug ordinaire | `fix/` |
| `hotfix` / `urgent` / `critical` | une correction urgente (par ex. un `main` cassé) | `hotfix/` |

Dès qu'un label correspondant est posé (par le propriétaire du dépôt ou un
collaborateur — ce dépôt étant public, un label posé par une personne
extérieure seule ne déclenche rien), `branch-from-issue.yml` crée
`<préfixe>/<numéro-issue>-<titre-slugifié>` à partir de `main` et commente
le nom de la branche sur l'issue. Récupérez cette branche ; personne
n'invente de nom de branche à la main.

Vous pouvez aussi créer une branche à la main sans ouvrir d'issue au
préalable — il suffit de respecter la même convention de préfixe.

## Pull requests et fusion

1. Ouvrez une PR depuis votre branche vers `main`.
2. Le workflow `ci.yml` s'exécute automatiquement : build + test hôte, une
   matrice de cross-build par architecture, et des tests de démarrage /
   isolation de fautes QEMU pour x86_64/aarch64/riscv64.
3. Une revue approbative du propriétaire du dépôt est requise — imposée
   via `.github/CODEOWNERS` (`* @omjavaheri`) associé à la règle de
   protection de branche qui l'exige — avant même que le bouton de fusion
   ne soit disponible.
4. Une fois approuvée et fusionnée : la branche source est supprimée
   automatiquement, et `release.yml` attend que la CI signale un succès
   sur le nouveau commit `main`, puis tague et publie une nouvelle
   GitHub Release, en incrémentant automatiquement la version `PATCH`
   (`v0.1.0` → `v0.1.1` → …) depuis le dernier tag existant. Une
   incrémentation `MINOR`/`MAJOR` se fait via un `git tag` manuel ; la
   release automatique suivante continue d'incrémenter `PATCH` à partir du
   tag le plus récent.

Écrivez `Closes #<numéro-issue>` dans la description de la PR pour que sa
fusion ferme aussi automatiquement l'issue — un comportement natif de
GitHub, que les workflows de ce dépôt n'ont pas besoin d'implémenter.

## Cycle de vie des issues

`issue-lifecycle.yml` gère deux cas que `branch-from-issue.yml` ne couvre
pas :

- **Les issues fermées sont verrouillées immédiatement** — l'approximation
  la plus proche disponible de « les issues fermées restent un
  enregistrement permanent » (GitHub n'a aucun moyen de rendre une issue
  véritablement non-rouvrable, même pour le propriétaire ; le verrouillage
  ne fait que restreindre les commentaires/réouvertures ultérieurs).
- **La branche auto-créée d'une issue supprimée est supprimée aussi** —
  « supprimer automatiquement les branches source » ne se déclenche que
  lors de la fusion d'une PR, donc une issue supprimée avant que sa branche
  n'atteigne jamais une PR laisserait sinon cette branche indéfiniment. Le
  workflow recherche les trois préfixes
  `feature/<N>-`/`fix/<N>-`/`hotfix/<N>-` pour le numéro de l'issue
  supprimée et retire tout ce qu'il trouve.

## Configuration locale : intercepter un commit sur `main` avant même de pousser

La protection de branche côté serveur ne rejette qu'un `push` — elle ne
peut pas empêcher un commit *local* effectué directement sur votre propre
`main` local, puisque git est distribué et qu'aucun serveur n'intervient
dans un `git commit`. Pointez git vers les hooks suivis de ce dépôt une
fois par clone pour intercepter cela aussi localement, immédiatement :

```bash
git config core.hooksPath .githooks
```

`.githooks/pre-commit` refuse alors tout commit effectué en étant sur
`main`, avec un renvoi vers le flux issue → branche → PR ci-dessus.

## Conventions de codage

Le détail complet vit dans les notes de travail locales de ce projet (non
suivies par git), mais les règles structurantes que tout relecteur de PR
appliquera réellement sont :

- Chaque fichier source porte un commentaire de documentation d'en-tête :
  Objectif, référence d'architecture, position dans le système,
  sécurité/invariants.
- Chaque bloc `unsafe` a besoin d'un commentaire `// SAFETY:` expliquant
  pourquoi il est sûr.
- `panic = "abort"` dans tout le workspace — exactement un
  `#[panic_handler]`, vivant dans le crate binaire final, pas dans une
  bibliothèque `hal-<arch>`.
- Aucun `#[cfg(target_arch)]` au-dessus de la HAL — le code spécifique à
  une architecture reste dans les crates `hal-<arch>`.
- Les commits utilisent des préfixes qui distinguent le squelette de la
  logique réelle : `scaffold:`, `feat:`, `fix:`, `docs:`, `refactor:`,
  `test:`.
- Le build et les tests doivent être verts avant chaque commit
  (`cargo build` + `cargo test`, aucun nouveau warning).
