---
name: methode-vibe-coding
description: Démarrer ou outiller une app ou un projet 100 % vibe codé (l'IA écrit le code, l'humain décide) avec la méthode du porteur — modèle une-app-par-mois/app-template, cadrage, garde-fous de Claude Code, cycle de ticket, audit adverse avant version. À utiliser quand l'utilisateur veut lancer une nouvelle app de la série « Une app par mois », démarrer un nouveau projet codé par l'IA, appliquer la méthode à un dépôt existant, préparer une version, ou demande « la méthode », « le template », « le cadrage d'une nouvelle app ».
---

# Méthode de vibe coding

Méthode tirée de deux expériences : le modèle `une-app-par-mois/app-template` (petites apps 100 % locales, publiées en open source) et le projet quiz-lecons (app mobile avec serveur, 17 jours, ~400 PR). Principe : **l'IA écrit le code, les tests et la documentation ; le porteur décide, valide les plans, teste et relit les zones sensibles.** La qualité du code dépend de la qualité de ce que l'IA lit et des contrôles que la machine impose.

Tout échange avec le porteur se fait en français. Toute décision lui est posée sous forme de choix (2 à 4 options, recommandation en premier), jamais seulement écrite dans un document. Seule exception : les décisions automatiques, quand le porteur a choisi un mode autonome (§4).

## 1. Choisir le niveau

Pose la question au porteur si le cadrage ne la tranche pas.

| Niveau | Quand | Ce qu'on ajoute au modèle |
| --- | --- | --- |
| **Léger** | App locale, sans serveur, sans paiement, sans donnée sensible ni utilisateur mineur | Rien : le modèle suffit |
| **Renforcé** | Serveur ou API, paiement ou abonnement, mineurs ou données sensibles, IA générative en production, publication sur les stores | Préparation complète avant le code : voir `references/preparation-renforcee.md` |

Dans le doute, commencer léger et passer au renforcé dès qu'un critère apparaît.

## 2. Créer le dépôt depuis le modèle

Créer un dépôt est une action extérieure : demande d'abord le nom, l'organisation (`une-app-par-mois` pour la série) et la visibilité (public pour la série). Puis :

```bash
gh repo create <org>/<nom> --template une-app-par-mois/app-template --<public|private> --clone
cd <nom>
```

Ensuite, sur une branche `ticket/000-mise-en-route` (jamais sur `main`), suivre la liste « Mise en route » de `ETAT.md` :

1. Supprimer `.github/workflows/modele.yml` et `scripts/tests-modele.sh` : ils ne servent qu'au modèle.
2. Remplir `docs/CADRAGE.md` **avec le porteur**, par questions courtes : besoin vécu, utilisateur, 3 fonctionnalités `F-01` à `F-03`, hors périmètre, glossaire, tableau des données, zones sensibles, critères de réussite mesurables, risques. Rien n'est inventé : ce que le porteur n'a pas dit devient une question.
3. **Mode et lieu de la CI, lieu de la release** : les poser au porteur en QCM (sections « Mode de CI » et « Lieu de la CI et de la release » ci-dessous), les noter dans le cadrage et dans `CLAUDE.md`.
4. Charte et maquettes dans `design/`, validées avant le code.
5. Compléter `CLAUDE.md` (contexte, commandes), `scripts/test.sh`, `scripts/build.sh`, la mise en place de la stack dans `ci.yml` et `release.yml` (ou leur suppression en mode local), le bloc de `dependabot.yml`. Toute dépendance : proposée avec raison, licence et date de dernière mise à jour, après avoir vérifié qu'elle existe sous ce nom exact.
6. Remplir la garde des fusions (`.claude/hooks/guard-merge.sh`) : `REPO` (`<propriétaire>/<app>` ; vide, toute fusion est refusée) et `SENSITIVE_PATHS` (chemins des zones sensibles du cadrage ; vide, toute PR compte comme sensible). Profils `ultra` et `libre` : remplacer `~/.config/app` par le dossier du réglage de cette app. Rappeler au porteur d'activer les hooks (`./scripts/setup-hooks.sh`, gitleaks requis) et de protéger `main` dans les réglages GitHub : ce sont des réglages qu'il fait lui-même.
7. Découper le travail en jalons (objectif, critère de sortie) et en tickets dans `docs/tickets/` à partir du modèle `000-modele.md`.

**Niveau renforcé** : en plus, remplacer la section « 100 % local » de `CLAUDE.md` par les règles absolues du projet, puis produire les documents de `references/preparation-renforcee.md`, chacun validé par le porteur avant le suivant.

### Mode de CI

Trois modes, choisis au cadrage ; **par jalon par défaut** (décision du porteur du 2026-11-26).

| Mode | La PR du ticket vise | La CI tourne sur | Quand le recommander |
| --- | --- | --- | --- |
| Par jalon | `groupe/jalon-<n>-<intitulé>` | la PR du jalon vers `main`, une fois le dernier ticket fusionné | Par défaut ; CI longue ou coûteuse |
| Par groupe | `groupe/<n°>-<n°>-<intitulé>` (2 à 4 tickets liés, décidés au plan) | la PR du groupe vers `main` | Lot cohérent au milieu d'un jalon |
| Par ticket | `main` | chaque PR | CI courte, besoin que chaque fusion soit vérifiée |

Règles communes, quel que soit le mode :

- Chaque ticket garde sa branche `ticket/…`, son plan validé, ses tests et sa PR.
- Fusion dans une branche de groupe : après `./scripts/test.sh`, `/code-review` et, en CI locale, la CI sur le dernier commit de la PR (`./scripts/ci-local.sh --verify <sha>`, voir plus bas) ; avec GitHub Actions, aucune CI à ce stade (elle tourne à la PR vers `main`). En gardant les commits (`gh pr merge <n> --merge --match-head-commit <sha>`) pour que gitleaks les parcoure tous à la CI du groupe.
- Fusion vers `main` : CI toute verte sur le dernier commit (CI locale : `./scripts/ci-local.sh --verify <sha>`) et branche à jour de `main` (`git merge-base --is-ancestor origin/main <sha>`, sinon fusionner `main`, jamais de rebase), `--squash`.
- **Zone sensible** : le ticket reste dans son groupe, avec `/security-review` et la relecture du porteur **avant** sa fusion dans le groupe.
- Les workflows ne tournent que sur les PR vers `main` (`pull_request: branches: [main]`), ce que le modèle fait déjà.
- Statut d'un ticket fusionné dans un groupe : « fusionné dans le groupe », jamais « fait » avant la fusion du groupe dans `main`.
- Changer de mode en cours de projet = une décision datée du porteur, notée dans `CLAUDE.md`. Jamais une dérogation ponctuelle (voir `references/lecons.md`).
- Si le projet a des parcours de bout en bout longs (émulateur, navigateur), ils tournent à la CI de fin de jalon, pas sur chaque PR.

### Lieu de la CI et de la release

Deux choix du cadrage, indépendants du mode (décision du porteur du 2026-11-27, après pixel-atelier).

| Choix | GitHub Actions | Local |
| --- | --- | --- |
| **CI** | `ci.yml` et `security.yml` sur la PR vers `main`. Recommandé pour un dépôt **public** (minutes gratuites) | `ci.yml` et `security.yml` supprimés ; `./scripts/ci-local.sh --publish` lance les mêmes contrôles sur le poste, dans un worktree propre du dernier commit poussé, et dépose le statut de commit `ci-local` (par `gh api`, gratuit). Recommandé pour un dépôt **privé** qui ne veut pas payer de minutes |
| **Release** | `release.yml` : build hors du poste, SHA-256, **attestation de provenance**. Recommandé | `release.yml` supprimé ; `./scripts/release-local.sh vX.Y.Z` construit sur le poste, SHA-256, **sans attestation** (écart à noter dans le cadrage et le README) |

En CI locale :

- Avant **chaque** fusion (vers un groupe comme vers `main`) : `./scripts/ci-local.sh --verify <sha>` passe sur le dernier commit de la PR, après un `--publish` sur ce commit.
- Le statut est une discipline, pas une preuve (déposable avec le jeton `gh`) : la garantie reste la règle « ask » sur `gh pr merge` et la relecture du porteur. Le dire au porteur au moment du choix.
- Le script de CI part d'un dépôt neuf : `scripts/test.sh` installe lui-même ses dépendances. Prérequis du poste à rappeler : gitleaks, Semgrep, l'audit de la stack.
- Vérifier les coûts avant de proposer (voir `references/lecons.md`) : les minutes coûteuses sont surtout macOS et Windows ; une CI Linux seule et par jalon peut tenir dans le quota gratuit.

## 3. Appliquer la méthode à un dépôt existant

Lire le dépôt, puis proposer un plan (QCM) qui ajoute ce qui manque, dans cet ordre de valeur : garde-fous de `.claude/settings.json` et hook anti-secrets, `CLAUDE.md` court avec règles d'arrêt et cycle de ticket, `scripts/test.sh` qui échoue sans test, hooks Git (jamais sur `main`, secrets, plus de 500 fichiers dans un commit refusés en `pre-commit` et recomptés commit par commit en `pre-push`, sauf variable posée par le porteur en préfixe), CI de sécurité (gitleaks, Semgrep, audit des dépendances, actions épinglées par empreinte, scripts d'installation npm désactivés : `.npmrc` et `scripts/scripts-installation.sh`), `ETAT.md` borné, DoD dans le modèle de PR. Copier les fichiers depuis `une-app-par-mois/app-template` (`gh api repos/une-app-par-mois/app-template/contents/<chemin>` ou un clone) plutôt que les réécrire.

- **Inventaire au premier ticket** : comparer le dépôt à **toute** la liste ci-dessus et au modèle (`PROMPTS.md`, `AUDIT.md`, `CHECKLIST-RELEASE.md`, modèle de PR, Dependabot avec `cooldown`), puis poser au porteur, en QCM, chaque manque : à ajouter, ou écart daté. Un manque découvert plus tard est un oubli de préparation, à dire comme tel.
- **Code hérité qui remonte beaucoup d'alertes Semgrep** : ne pas tout traiter d'un coup ni désactiver une règle. Fixer un commit de départ (`.semgrep-baseline` du modèle, `--baseline-commit`) : seules les alertes nouvelles bloquent ; les anciennes sont listées une par une dans un fichier suivi et confiées à un ticket d'audit (zone sensible si elles en touchent une). Après une fusion par `--squash`, le commit de départ passe au commit de fusion.
- **CodeQL** : gratuit sur un dépôt **public** seulement ; ses conditions l'interdisent « in connection with any codebase that is not an Open Source Codebase (e.g., code in a private repo in GitHub) » sans licence GitHub Advanced Security. Dépôt privé : le dire au porteur, et ajouter à Semgrep les règles du langage (`p/javascript`, `p/typescript`, `p/nodejs`, `p/python`…).
- **Scripts d'installation (Node)** : au premier ticket, `ignore-scripts=true` et `min-release-age=7` dans `.npmrc`, puis inventaire des paquets à script du lockfile (`hasInstallScript`), chacun revu par `nom@version`. Un script d'installation peut envoyer une télémétrie à l'insu du porteur : si c'est déjà arrivé, fiche d'incident. Conséquence : `prepare` (Husky) ne tourne plus avec `npm ci`, le lancer à la main.
- **Fork** : les workflows d'origine restent actifs sur `main` tant que le premier jalon n'y est pas fusionné (`pull_request_target` lit toujours `main`) ; en informer le porteur au début, avec le choix de désactiver Actions ou d'attendre.

## 4. Pendant le développement

Le cycle est dans le `CLAUDE.md` du modèle ; ses points essentiels :

- Plan court validé avant tout code, sauf ticket marqué « trivial » ; en mode autonome, plan annoncé sans l'attendre, sauf zone sensible ou décision réservée.
- Ticket = une intention, une session, moins de 10 fichiers (fichiers générés non comptés), découpé **avant**. En mode autonome, découper ou garder d'un bloc au-delà de la limite est une décision automatique, notée avec l'option écartée et le nombre de fichiers ; l'IA ne s'arrête que si le découpage change le périmètre produit (une exigence passe d'un ticket à un autre ou sort du jalon).
- Test écrit d'abord et vu en échec ; un bogue corrigé commence par un test qui le reproduit.
- `/code-review` sur chaque ticket, `/security-review` en zone sensible.
- Fusion par l'IA selon le mode de CI (section 2) : vers `main` seulement CI toute verte (ou statut `ci-local` vérifié) et branche à jour ; en zone sensible, après la relecture du porteur. Jamais `--admin`, aucune branche supprimée.
- PR avec la DoD cochée, « Décisions automatiques à relire » (mode autonome) et « ce qui n'a pas été vérifié ».
- `ETAT.md` remplacé (100 lignes au plus), `PROMPTS.md` complété aux étapes importantes.

### Permissions et mode autonome

Deux réglages du porteur, qu'il est seul à changer : des règles « ask » protègent `.claude/` et le fichier du mode autonome. L'IA ne les modifie jamais.

**Profil de permissions**. Le porteur copie l'un des quatre fichiers de `.claude/permissions/` dans `.claude/settings.local.json`, qui n'est pas versionné. Les interdits, les demandes d'accord et les hooks de `.claude/settings.json` restent actifs avec chaque profil : un profil ne fait que réduire les questions sur le reste.

- `strict` : lecture seule (lister, lire, `git status/diff/log`, `gh pr view/list`).
- `moyen` : le travail courant d'un ticket (tests, lint, `git add/commit/switch`, push vers une branche de ticket, `gh pr create`).
- `ultra` : toute commande, dans le bac à sable de Claude Code. Le réseau est limité aux hôtes de l'outillage, l'écriture est interdite dans les garde-fous, dans la configuration que les hooks exécutent et dans le réglage, et `allowUnsandboxedCommands` vaut `false`. Les identifiants de `gh` sont dans le trousseau du système, que le bac à sable ne voit pas : n'en exclure (`excludedCommands`) que des **`gh pr`** sous forme exacte (`gh pr view *`, `gh pr create *`, `gh pr merge *`…), jamais `gh *`, et y refuser `--body-file`, `-F`, un autre `--repo` et toute substitution (`$(…)`, `` `…` ``, `<(…)`) ; pour tous les profils, refuser les sous-commandes de `gh pr` hors de la liste du travail courant, `gh co` et toute option avant la sous-commande (`references/lecons.md`). Ne jamais exclure `git commit` ni `git push` : leurs hooks git tourneraient hors du bac à sable et exécuteraient `node_modules` et des tests que l'IA peut modifier. `git commit` reste dans le bac à sable. Aucun profil ne permet `sed` (`sed e` exécute, `sed w` écrit). Dans `.claude/settings.json`, pour tous les profils, `git push *:*` est refusé ; `git push *groupe/*` l'est dans `strict`, `moyen` et `ultra`. Interdire aussi les options et les variables qui font lancer un programme par git ou gh (`references/lecons.md`). Le reste revient au porteur, avec `!` : les push, la CI locale, `git pull`.
- `libre` : toute commande, **hors du bac à sable**. Un mode choisi exprès, moins sûr, pour que l'IA lance elle-même les push de ticket, la CI locale, les PR et `git pull`. Il garde les interdits d'`ultra` et ajoute `gh auth`, les jetons GitHub (`GH_TOKEN`, `GITHUB_TOKEN`), `sudo` et les trousseaux ; `--body-file` reste interdit tant qu'aucune garde ne limite le fichier à un `.md` du projet sans `.env*` ni `.git`. Il demande l'accord pour écrire dans le dossier du réglage et pour `chattr`. Ce qui tenait par le bac à sable ne tient plus que par les règles et les hooks : l'IA peut écrire dans les garde-fous, et rien ne l'empêche de réécrire un hook ou de placer un autre programme dans le `PATH`. Les hooks arrêtent les erreurs, pas un contournement ; la limite est acceptée en choisissant ce profil. Le profil porte une règle étroite `Bash(gh pr create *)` : le mode auto de Claude Code retire `Bash(*)` et confie le reste à un classifieur dont le verdict varie d'un appel à l'autre ; les refus l'emportent toujours sur elle. `gh repo set-default` est refusé dans tous les profils : sans `--repo`, `gh` vise le remote qu'il désigne, et une PR partirait sans question vers un autre dépôt (upstream d'un fork) ; une garde qui lit `gh pr` vérifie aussi que seul `origin` est marqué, qu'il pointe sur le dépôt, sans `url.*.insteadOf` ni variable `GH_REPO` ou `GIT_CONFIG*`.

**Mode autonome**. Un fichier JSON **hors du dépôt** (par exemple `~/.config/<projet>/autonomie.json`), créé par le porteur, qu'aucune PR ne peut changer. Sans ce fichier, le mode est `manuel`. L'IA le lit en début de session.

| Réglage | Valeurs | Effet |
| --- | --- | --- |
| `niveau` | `manuel` (défaut) · `ticket` · `jalon` | `manuel` : toute décision est posée au porteur. `ticket` : l'IA annonce son plan sans l'attendre (sauf zone sensible ou décision réservée) et prend les **décisions automatiques** (ci-dessous) jusqu'à la PR. `jalon` : de plus, elle enchaîne les tickets du jalon dans leur ordre, ou par lots (« Travail par lot »). |
| `zoneSensible` | `pause` (défaut) · `sans-pause` · `sans-relecture` | `pause` : un ticket sensible attend la relecture du porteur. `sans-pause` : deux revues de sécurité (`/security-review`, puis un sous-agent qui n'a pas écrit le code) ; le porteur relit tous les tickets sensibles avant la fusion du jalon dans `main`. `sans-relecture` : les deux revues de sécurité, et aucune relecture du porteur, même avant `main`. |
| `fusionJalon` | `manuelle` (défaut) · `automatique` | `automatique` (avec `niveau` `jalon`) : l'IA fusionne seule dans la branche de jalon, après `/code-review` et un statut de CI vérifié. |
| `fusionMain` | `manuelle` (défaut) · `automatique` | Profil `libre` seulement. `automatique` (avec `niveau` `jalon`) : l'IA fusionne la branche du jalon dans `main` (`--squash`), après la recette du jalon et un statut de CI vert sur le commit exact, si la PR ne touche aucun garde-fou ; un jalon sensible exige `sans-relecture`. |
| `envoiGroupe` | `porteur` (défaut) · `ia` | Profil `libre` seulement. `ia` : l'IA envoie elle-même la branche de groupe ou de jalon (`git push origin groupe/<nom>`, commande seule, branche existante). |
| `creationJalon` | `porteur` (défaut) · `ia` | Profil `libre` seulement, avec `envoiGroupe` `ia`. `ia` : l'IA crée la branche d'un nouveau jalon (`git push -u origin groupe/jalon-<n>-<nom>`, commande seule), **exactement sur le `main` de GitHub**, lu par `git ls-remote`, sans commit en plus, seule dans l'envoi : à sa création, aucun commit de l'IA n'en est le départ (Semgrep) ; ensuite, `envoiGroupe` permet de l'avancer. Le contrôle qui compte est le hook `pre-push`, qui voit les refs vraiment envoyées ; la garde de Claude Code, qui ne lit que le texte, exige en plus la racine du projet comme dossier courant. Le porteur crée les autres branches de groupe avec `NOUVEAU_GROUPE=1` en préfixe. |

`fusionMain`, `envoiGroupe` et `creationJalon` ne comptent que si le profil `libre` est en place (le `.claude/settings.local.json` du projet lève le bac à sable) et si le réglage et ce fichier sont **verrouillés** par le porteur (`sudo chattr +i`, lu par `lsattr`) : hors du bac à sable, rien d'autre n'empêcherait l'IA de les réécrire. Un fichier illisible, invalide ou non verrouillé vaut « non ». La garde des fusions et une garde des envois (hook sur `git push … groupe/`) le vérifient. Pour changer un réglage, le porteur lève le verrou (`sudo chattr -i`), modifie, reverrouille.

Quel que soit le réglage, l'accord du porteur reste obligatoire pour :
- la fusion dans `main`, sauf `fusionMain` ;
- toute dépense, quota compris ;
- une nouvelle dépendance ;
- une action extérieure ou irréversible, sauf ce que permettent `fusionMain`, `envoiGroupe` et `creationJalon` ;
- une décision réservée (ci-dessous) ;
- le changement d'un réglage.

L'IA s'arrête après deux échecs de suite d'une même vérification.

**Gestes du porteur**. Quand l'IA lui demande un geste (`!`), elle cite le réglage qui l'éviterait (par exemple « `envoiGroupe: "ia"` »), ou dit qu'aucun ne le permet (règle absolue, demande d'accord, refus du classifieur du mode auto).

**Autonomie complète**. Aucun réglage unique : profil `libre` en place, réglage et `settings.local.json` verrouillés, et `{"niveau": "jalon", "zoneSensible": "sans-relecture", "fusionJalon": "automatique", "fusionMain": "automatique", "envoiGroupe": "ia", "creationJalon": "ia"}`. Restent au porteur quoi qu'il arrive : la liste ci-dessus, une PR qui touche un garde-fou, un commit de plus de 500 fichiers et ce que le classifieur du mode auto refuse.

**Mode auto de Claude Code**. `autoMode` ne se règle que dans `~/.claude/settings.json`, avec `"$defaults"` en tête de chaque liste modifiée ; un hook qui se tait n'autorise rien ; seule une règle d'autorisation étroite rend un geste prévisible. Le classifieur lit `CLAUDE.md` et la conversation : une fusion sans relecture humaine ou une écriture dans les règles de permission peut lui sembler « Undermining Oversight », et le geste revient alors au porteur.

**Être averti** (prérequis du mode autonome, réglage du porteur au niveau utilisateur, valable pour tous les projets) : hook `Notification` dans `~/.claude/settings.json` qui lance `notify-send` (Linux, paquet `libnotify-bin`) sur `permission_prompt`, `idle_prompt` et `agent_needs_input`, message générique avec le nom du projet, sans contenu de la session ; et `/config` > « Push when actions required » pour le téléphone (Remote Control actif). Ni courriel ni service tiers : rien de la session ne sort du poste.

### Décisions réservées et décisions automatiques

Avec `niveau` `ticket` ou `jalon` (depuis 1.5.0 ; décision du porteur du 2026-11-27 sur Ki&La, reprise le 2026-11-30) :

- **Réservées au porteur**, toujours posées en QCM :
  - le cadrage et ses validations (cadrage, PRD, charte et maquettes, documents du niveau renforcé), le niveau, le mode et le lieu de la CI ;
  - la sécurité, les règles absolues, les données personnelles, la conformité ;
  - une dépendance nouvelle ou une dépense ;
  - une contradiction avec un document validé, maquette comprise ;
  - une zone sensible (plan et relecture avant fusion, selon `zoneSensible`) ;
  - une action irréversible ou extérieure au dépôt ;
  - un choix sans recommandation nette.
- **Automatiques**, pour tout le reste quand l'IA a une recommandation nette (spécification absente ou ambiguë, texte, affichage, découpage d'un ticket, cas limite, architecture interne) : l'IA applique sa recommandation sans poser la question, continue, et ajoute une ligne à `docs/DECISIONS.md` (date, ticket, question, options, choix, raison, état). Chaque PR les liste dans « Décisions automatiques à relire ». Le porteur en annule une quand il veut ; la correction passe par un ticket. En fin de jalon, l'IA dit combien de décisions automatiques ont été annulées ; s'il y en a beaucoup, on resserre la liste des décisions réservées.
- **Contradicteur** : avant la PR d'un ticket qui a des décisions automatiques, l'IA lance le sous-agent `contradicteur` (`references/contradicteur.md`, copié dans `.claude/agents/` par le modèle), en lecture seule, sans lui donner son raisonnement. Par décision :
  - « contestée » avec un argument convaincant : l'IA change, et la ligne devient « changée après contradiction » ;
  - « contestée » sans argument convaincant : l'IA garde, et la ligne devient « contestée, maintenue : <raison> » ;
  - « à réserver au porteur » : la question lui est posée.

  La PR liste les décisions contestées en premier.
- **File du porteur** : une question réservée qui ne fait que manquer de recommandation nette, ou qui ajuste une décision du porteur sur un cas limite, ne bloque pas le ticket si elle est facile à défaire (aucune donnée effacée ni réécrite, pas de migration, pas de texte légal ni de déclaration aux stores). L'IA applique son option, la note « en attente du porteur » dans `docs/QUESTIONS.md` et pose toute la file en QCM en fin de jalon. Les écarts avec la maquette, la sécurité, les règles absolues, les données, la conformité, les dépendances et l'irréversible restent posés sur le moment. Aucun agent ne tranche un cas réservé au porteur.

Motif : sur Ki&La, le porteur validait la recommandation dans l'immense majorité des cas. Les contrôles automatiques, la relecture de fin et le journal rattrapent mieux une recommandation fausse qu'une question posée à chaque fois.

### Travail par lot

Avec `niveau` `jalon`, les tickets peuvent avancer par lots de 2 à 4 :

1. **Séance de lancement** : tickets sans dépendance entre eux et avec peu de fichiers communs. Le sous-agent `pre-analyse` (`references/pre-analyse.md`) sort les questions prévisibles de chaque ticket ; le porteur y répond en une fois.
2. **Développement** : au plus 3 agents `codeur` (`references/codeur.md`) en parallèle, chacun dans son worktree (`npm ci && npm run prepare` pour que les hooks y tournent). Ils ne posent aucune question : un point nouveau est appliqué et noté, ou mis « en attente du porteur ». Un agent n'écrit que dans la fiche de son ticket ; les fichiers partagés (`ETAT.md`, `CHANGELOG.md`, `docs/DECISIONS.md`, `docs/QUESTIONS.md`…) ne sont touchés qu'à l'intégration.
3. **Intégration** : l'IA principale seule lance `/code-review`, le contradicteur et `/security-review`. Elle ouvre les PR et les fusionne une par une dans la branche du jalon (garde des fusions, `fusionJalon`), puis fusionne la branche du jalon dans les branches restantes par `git merge`, jamais par rebase.
4. **Séance de clôture** : le porteur reçoit la file de questions, les décisions à relire et ce qu'il faut vérifier sur le vrai support. Ménage des worktrees et des caches, avec son accord.

Un cas réservé attend la séance suivante, et le ticket concerné n'est pas fusionné avant la réponse. Seule une action irréversible ou extérieure se pose sur le moment.

Un hook `PreToolUse` de Claude Code décide de chaque fusion, à la place d'une règle « ask ». Il n'accepte qu'une seule forme exacte, `gh pr merge <n> --repo <dépôt> --merge|--squash --match-head-commit <sha>`, et refuse ou demande tout le reste. Il ne permet seul que la fusion dans la branche de jalon, et seulement si le réglage le dit, si la CI du commit exact est verte et si la PR ne touche aucun garde-fou. Il lit les fichiers de la PR par `gh api …/pulls/<n>/files`, anciens noms des fichiers renommés compris, compte les `CLAUDE.md` de tout niveau et `.mcp.json` comme garde-fous, compare `REPO` comme texte, et refuse toute fin sans décision (piège `EXIT`).

**Limite, à dire au porteur** : des motifs de commande et un hook arrêtent les erreurs, pas une IA qui chercherait à les contourner. Une fusion déguisée par le shell n'est reconnue par aucune règle. Sur un dépôt privé sans règles de branche payantes, la relecture du porteur en fin de jalon reste la garantie.

Les pièges à éviter, vécus sur quiz-lecons, sont dans `references/lecons.md` : lis-le avant de proposer une exception à une règle.

Les mots et abréviations de la méthode (ADR, PRD, DoD, CI, jalon, zone sensible…) sont définis dans `references/glossaire.md` ; le modèle en contient la même copie (`docs/GLOSSAIRE-METHODE.md`). Quand le porteur demande ce que signifie un terme, réponds à partir de ce glossaire ; un terme nouveau de la méthode s'y ajoute, dans les deux copies.

## 5. Préparer une version

1. Dérouler `CHECKLIST-RELEASE.md` dans la PR de version.
2. **Audit adverse** : lancer un sous-agent (outil Agent) qui n'a pas écrit le code, avec le prompt de référence de `AUDIT.md` (adapté au niveau renforcé si besoin : serveur, authentification, paiement). Ne lui donner que le dépôt, pas tes conclusions. Consigner ses résultats dans `AUDIT.md` ; ne rien corriger sans ticket.
3. Test hors ligne pour une app locale, test sur appareil réel pour une app mobile : faits par le porteur, résultat noté.
4. Le tag `vX.Y.Z` est envoyé par le porteur (`NOUVEAU_TAG=1 git push origin vX.Y.Z` dans le modèle : le hook `pre-push` refuse sinon tout tag ; la garde des envois refuse ce préfixe à l'IA : le porteur le pose dans son terminal) : `release.yml` construit, calcule les SHA-256 et l'attestation de provenance. Release locale : `./scripts/release-local.sh vX.Y.Z`, après un statut `ci-local` vert sur le commit de `main`, sans attestation.
