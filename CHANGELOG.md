# Changelog

## [1.9.1] — 2026-12-09
  
  - Modes de CI (§2) : contradiction levée sur la fusion dans une branche de groupe. En CI locale, `./scripts/ci-local.sh --verify <sha>` passe avant **chaque** fusion, vers un groupe comme 
  vers `main` ; avec GitHub Actions, aucune CI avant la PR vers `main`. Leçon de pixel-atelier (jalon 6).

## [1.9.0] — 2026-12-04

- Mode autonome (§4) : option `creationJalon` du profil `libre` (avec `envoiGroupe` `ia`) : l'IA crée la branche d'un jalon par `git push -u origin groupe/jalon-<n>-<nom>` seule, exactement sur le `main` de GitHub (`git ls-remote`), sans commit en plus et absente de GitHub ; préréglage « autonomie complète » complété.
- Modèle `app-template` : `autonomie.sh` et la garde des envois (`guard-groupe.sh`) ; l'URL lue par `ls-remote` doit être l'URL d'envoi (`--get-url` : `insteadOf` et `pushInsteadOf` asymétriques), réglages trompeurs forcés, ni invite ni entrée standard. Leçons de pixel-atelier (ticket 055).
- Modèle, après revue du report : la borne de création est vérifiée dans `scripts/hooks/pre-push` (refs réellement envoyées : même nom, `HEAD` résolue en sa branche ; ni suppression ni envoi forcé, tag déplacé compris ; création seule dans l'envoi, URL de `REPO`) ; toute ref `refs/tags/*` refusée sauf `NOUVEAU_TAG=1` en préfixe, par le porteur (décision du 2026-12-04 : un `push.followTags` emmenait un tag local avec un envoi de ticket) ; empreinte nulle de toute longueur (sha256) ; la garde exige, pour tout envoi, la racine du projet comme dossier courant et `core.hooksPath` = `scripts/hooks` ; le porteur crée les autres branches de groupe avec `NOUVEAU_GROUPE=1` en préfixe ; `git switch --no-track`.
- Modèle, après relecture indépendante du report : `git send-pack`, `receive-pack` et `http-push` refusés ; options courtes groupées de `gh api` (`-iX POST`, `-if`) lues comme écritures ; URL d'envoi vérifiée pour tout envoi dès que `REPO` est rempli ; `scripts/hooks/pre-push` exécutable et `scripts/hooks/` identique à `origin/main` ; `NOUVEAU_TAG` posé par le porteur dans son terminal, jamais par une règle « ask ». Leçon du 065 de pixel-atelier : une garde textuelle est un fil d'alerte, pas une barrière.

## [1.8.0] — 2026-12-04

- Mode autonome (§4) : découper un ticket est une décision automatique (arrêt seulement si le périmètre produit change) ; fichiers générés non comptés dans les 10 fichiers ; un geste demandé au porteur cite le réglage qui l'éviterait ; préréglage « autonomie complète » ; mode auto de Claude Code (`autoMode`, `$defaults`, règles étroites) ; notifications quand une session attend (`notify-send`, push mobile), prérequis du mode autonome.
- Profil `libre` : règle étroite `Bash(gh pr create *)` ; `gh repo set-default` refusé dans tous les profils ; cible de `gh` vérifiée par la garde de `gh pr`.
- Hooks Git (§3, modèle `app-template`) : plus de 500 fichiers dans un commit refusés (`pre-commit`, puis chaque commit en `pre-push`), sauf variable posée par le porteur en préfixe. Leçons de pixel-atelier (ticket 054).

## [1.7.1] — 2026-12-02

- Règles de refus de `gh pr` (§4, modèle `app-template`) : `-R`, `-F` et `-B` refusés comme options (` -R x`, `-Rx`, `'-R'`, avant la sous-commande), jamais un mot qui les contient ; booléens courts groupables refusés (`-dR`, `-cF` : formes longues) ; `\` (continuation de ligne, écrit `\\` dans la règle), une URL de PR (`*://*/pull*`, insensible à la casse du schéma ; une autre URL, comme la ligne d'attribution, reste permise dans un corps), `gh pr new`, `GH_REPO`, `GH_HOST` refusés ; `-R` sur `comment` et `review` ; pas de règle de tabulation ni de saut de ligne (Claude Code normalise les blancs ; corps sur plusieurs lignes permis). Dans pixel-atelier, `*-R*` refusait un corps de PR sous `…-Repos-…` ; dans le modèle, `* -F *` et `*-R *` laissaient passer `-Fx`, `"-F"`, `-dR`. `tests-modele.sh` compare les règles comme Claude Code 2.1.336 (blancs normalisés, `\*` et `\\` échappés) et prouve chacune par un cas. Leçons de pixel-atelier (ticket 050).
- Liste fermée des sous-commandes `gh pr` (§4, modèle) : `checkout`, `close`, `reopen`, `ready`, `lock`, `unlock`, `update-branch`, `revert`, `gh co` et toute option avant la sous-commande refusés ; `comment` et `review` sans `--approve`, `--edit-last` ni `--delete-last`. En `libre`, une garde qui lit le texte n'arrête pas une commande fabriquée par le shell. Leçons de pixel-atelier (ticket 053).

## [1.7.0] — 2026-12-02

- Profil `libre` (§4) : toute commande hors du bac à sable, choisi exprès et moins sûr ; interdits d'`ultra`, plus `gh auth`, jetons GitHub, `sudo`. L'IA lance elle-même push de ticket, CI locale et PR.
- Mode autonome : `zoneSensible` `sans-relecture` (deux revues de sécurité, aucune relecture du porteur, même avant `main`) ; options du profil `libre`, chacune oui ou non : `fusionMain` (l'IA fusionne le jalon dans `main` après la recette et la CI) et `envoiGroupe` (l'IA envoie la branche de groupe). Elles exigent le profil en place et le réglage et `settings.local.json` verrouillés (`chattr +i`).
- `git push *groupe/*` passe de `settings.json` aux profils `strict`, `moyen` et `ultra` ; garde des envois vers `groupe/*` dans le modèle.
- Glossaire : « Profil libre ». Leçons de pixel-atelier (ticket 049).

## [1.6.0] — 2026-11-30

- Rôles de la méthode en agents du plugin (`agents/`) : `projectManager` (Chef de projet), `designer`, `developer` (Développeur), `architect` (Architecte), `reviewer` (Relecteur), sous les codes du glossaire de pixel-atelier. Lancés par `claude --agent methode-vibe-coding:<rôle>` ; le Rôle se lit dans le transcript (`agent-setting`).

## [1.5.0] — 2026-11-30

- Décisions réservées et décisions automatiques (§4), reprises de la PR #1 (Ki&La, 2026-11-27) et rattachées au mode autonome : en `ticket` ou `jalon`, l'IA applique sa recommandation nette hors des décisions réservées, la note dans `docs/DECISIONS.md` et la liste dans la PR ; en `manuel`, tout reste posé au porteur. Contradicteur avant chaque PR, file du porteur (`docs/QUESTIONS.md`), bilan des annulations en fin de jalon.
- Travail par lot (§4, `niveau` `jalon`) : pré-analyse, 3 agents `codeur` au plus en worktrees, intégration par l'IA principale, séances de lancement et de clôture. Définitions d'agents : `references/contradicteur.md`, `references/pre-analyse.md`, `references/codeur.md`, copiées dans `.claude/agents/` par le modèle.
- Glossaire : « Contradicteur », « Décision automatique », « File du porteur », « Travail par lot ». Leçons de Ki&La.

## [1.4.2] — 2026-11-30

- Aligné sur le modèle `app-template` (garde des fusions et profil `ultra` durcis après revue) : en `ultra`, seuls des `gh pr` sortent du bac à sable, sans `--body-file`, `-F`, autre `--repo` ni substitution ; aucune commande `git` exclue, `git commit` reste dedans, les push reviennent au porteur (§4).
- Mise en route (§2) : remplir `REPO` et `SENSITIVE_PATHS` de la garde des fusions, et le dossier du réglage dans `ultra`.
- §4 : aucun `sed` dans les profils ; `git push *:*` et `git push *groupe/*` refusés ; garde des fusions (fichiers par l'API avec anciens noms, `CLAUDE.md` de tout niveau et `.mcp.json`, piège `EXIT`, `REPO` comparé comme texte).
- Leçons : conflit AppArmor `bwrap-userns-restrict` sur Ubuntu, `git commit` et `git push` jamais exclus, push par refspec, `sed`, durcissements de la garde des fusions, `gh pr` exclu sans lecture de fichier ni autre dépôt.

## [1.4.1] — 2026-11-30

- `preparation-renforcee.md` aligné sur `SKILL.md` pour la fusion : l'IA fusionne selon le mode de CI ; vers `main`, CI verte, branche à jour et accord du porteur ; en zone sensible, après sa relecture (§1, §2.5, §5.2, §9.2, §9.3).

## [1.4.0] — 2026-11-29

- Pendant le développement (§4) : profils de permissions (`strict`, `moyen`, `ultra` dans le bac à sable), mode autonome hors du dépôt (`niveau`, `zoneSensible`, `fusionJalon`), hook de garde des fusions, ce qui reste toujours au porteur.
- Leçons de pixel-atelier (tickets 027 et 028) : bac à sable, exclusions sous forme exacte, deux sorties trouvées en revue. Glossaire : « Bac à sable », « Mode autonome », « Profil de permissions ».

## [1.3.0] — 2026-11-27

- Dépôt existant (§3) : scripts d'installation npm désactivés (`ignore-scripts`, `min-release-age`), inventaire revu par `nom@version`, fiche d'incident si une télémétrie est déjà partie.
- Leçons de pixel-atelier (ticket 020). Glossaire : « Script d'installation ».

## [1.2.0] — 2026-11-27

- Dépôt existant (§3) : inventaire complet des manques au premier ticket ; commit de départ Semgrep pour le code hérité ; CodeQL réservé aux dépôts publics (licence) ; workflows d'un fork actifs sur `main` jusqu'au premier jalon.
- Leçons de pixel-atelier (tickets 018 et 019). Glossaire : CodeQL précisé.

## [1.1.0] — 2026-11-27

- Lieu de la CI et de la release choisis au cadrage : GitHub Actions ou local (`scripts/ci-local.sh`, statut de commit `ci-local` vérifié avant chaque fusion ; `scripts/release-local.sh`, sans attestation de provenance). Modèle `app-template` mis à jour en conséquence.
- Glossaire : CI locale, statut de commit. Leçons de pixel-atelier.

## [1.0.0] — 2026-11-26

- Première version : niveaux léger et renforcé, mise en route depuis `une-app-par-mois/app-template`, modes de CI (par jalon, par groupe, par ticket), cycle d'un ticket, préparation d'une version avec audit adverse, leçons de quiz-lecons, glossaire de la méthode.
