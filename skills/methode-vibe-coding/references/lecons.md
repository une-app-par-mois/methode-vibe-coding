# Leçons de quiz-lecons (2026-11-10 → 2026-11-26)

App mobile + proxy, vibe codée en 17 jours : ~336 fiches de ticket, ~400 PR, 15 ADR, aucune fuite de secret ni de donnée d'enfant connue. Ce qui suit est ce qui a coûté, et la parade retenue.

| Piège vécu | Parade |
| --- | --- |
| Les dérogations au regroupement de tickets se sont empilées (7 dans la charte) jusqu'à devenir la règle | Le mode de CI (par ticket, par groupe, par jalon) est un choix du cadrage ; en changer est une décision datée, pas une dérogation. Une règle contournée deux fois est réécrite |
| `PROGRESS.md` a atteint 2 168 lignes et ne servait plus de point d'entrée | `ETAT.md` de 100 lignes au plus, remplacé ; l'historique est dans les PR |
| Deux fichiers d'état (`PROGRESS.md`, `SUIVI.md`) à tenir à jour | Un seul fichier d'état pendant le développement |
| 13 documents de règles qui se renvoient (`CLAUDE.md` → charte → conventions → DoD → outillage) | Niveau léger : `CLAUDE.md`, cadrage, conventions + DoD. Le détail ne va dans un document à part que s'il est long |
| DoD de 18 critères recopiée dans chaque PR | 6 à 8 critères ; ce que la machine vérifie sort de la DoD |
| Les tests passaient, mais les prétests sur appareil ont produit 84 fiches de correctifs (J8), puis deux autres jalons de correctifs | Prétest sur appareil réel par le porteur à la fin de **chaque** jalon |
| Parcours Maestro : 19 à 28 min par PR, exécuteur auto-hébergé fragile (téléphone branché, disque plein, passage de minuit) | Parcours de bout en bout en campagne de fin de jalon seulement |
| La relecture des zones sensibles par le porteur arrivait après la fusion | Relecture **avant** la fusion, mais seulement sur les zones sensibles |
| `npm run check` (typage incrémental) masquait des erreurs | Avant une fusion importante, typage complet sans cache |
| Node par défaut du poste ≠ Node du projet : tests faussement rouges | Version de l'outil fixée dans le dépôt et chargée par les hooks |
| Un hook anti-secrets refuse aussi les commandes qui *parlent* de `.env` (corps de PR, tests du hook) | Écrire ces textes dans un fichier (outil d'écriture), puis `--body-file` |

## Ce qui a tenu et qu'il faut garder

- Glossaire « un mot par notion » : le vocabulaire n'a pas dérivé en 300 tickets.
- Exigences numérotées citées dans le code et le nom des tests.
- Interdits absolus doublés par la machine (permissions `deny`, hooks, lint, tests).
- Plan validé avant le code ; « rien hors maquette sans validation ».
- « Ce qui n'a pas été vérifié » dans chaque PR.
- Décisions posées au porteur en QCM, avec la recommandation en premier.
- Boîte à idées séparée du périmètre : l'IA ne code jamais une idée directement.

## Leçons de pixel-atelier (2026-11-27)

| Piège vécu | Parade |
| --- | --- |
| La CI d'upstream (3 OS, VS Code, Vercel) coûtait trop cher sur un dépôt privé | Lieu de la CI choisi au cadrage : CI locale (`scripts/ci-local.sh`, statut `ci-local` vérifié avant chaque fusion) ; vérifier les minutes avant de proposer |
| Le `.gitleaks.toml` d'upstream remplaçait les règles par défaut : gitleaks ne détectait plus rien | Le premier ticket **prouve** chaque garde-fou avec un faux secret ; `[extend] useDefault = true` |
| `npm audit fix` a modifié des dépendances non demandées | Après toute commande npm, comparer le lockfile ; seules les dépendances validées changent |
| `gh` visait le dépôt d'upstream par défaut (fork) | `gh repo set-default` dès la mise en route ; les scripts lisent le dépôt de `origin` |
| La préparation n'avait repris que gitleaks : Semgrep, `PROMPTS.md`, `AUDIT.md`, la checklist et la DoD dans le modèle de PR manquaient, découverts par le porteur | Inventaire complet des manques au premier ticket (SKILL.md §3), chaque manque posé en QCM |
| CodeQL proposé par le modèle, mais interdit par sa licence sur un dépôt privé | Vérifier la licence d'un outil avant de le proposer ; dépôt privé : Semgrep avec les règles du langage |
| 198 alertes Semgrep dans le code hérité | Commit de départ (`--baseline-commit`) : seules les nouvelles bloquent ; les anciennes listées et auditées dans un ticket |
| `:include .gitignore` dans `.semgrepignore` : Semgrep ignore les négations (`!`), des fichiers suivis (`.claude/hooks/`) n'étaient pas analysés | Écrire la liste d'exclusion à la main ; vérifier la liste des fichiers analysés |
| `--metrics=off` ne coupait pas l'appel de version de Semgrep | `SEMGREP_ENABLE_VERSION_CHECK=0` en plus |
| « PR Title » d'upstream échouait à chaque PR : `pull_request_target` lit les workflows de `main`, pas ceux de la branche du jalon | Prévenir le porteur dès la mise en route d'un fork ; désactiver Actions ou attendre la fusion du jalon |
| `@scarf/scarf` (dépendance de développement) envoyait une télémétrie d'installation à chaque `npm ci` depuis le début du fork, contre la règle « aucune télémétrie » | `ignore-scripts=true` dès le premier ticket ; paquets à script d'installation revus par `nom@version` dans un contrôle bloquant ; fiche d'incident |
| `ignore-scripts=true` empêche `npm ci` de lancer `prepare` : les hooks Husky ne s'activent plus | Documenter `npm ci && npm run prepare` dans `CLAUDE.md` le jour même |

## Leçons de pixel-atelier : permissions et bac à sable (2026-11-29)

| Piège vécu | Parade |
| --- | --- |
| Le porteur voulait moins de demandes d'accord sans tout permettre | Trois profils de permissions et un mode autonome hors du dépôt (SKILL.md §4) ; un hook décide des fusions, `main` reste au porteur |
| `strict` semblait plus permissif qu'`ultra` | Expliquer les deux axes : ce que l'IA lance sans demander, et où la commande s'exécute (le bac à sable) |
| Sur un Ubuntu récent, le bac à sable (bubblewrap) ne démarrait pas | Profil AppArmor pour `bwrap`, installé par le porteur |
| Le profil `bwrap-userns-restrict` du paquet `apparmor` porte le même nom que le profil `bwrap` du porteur et se charge après lui : toute commande échoue dans le bac à sable (« apply-seccomp: write /proc/self/setgroups … Permission denied ») | Le porteur le désactive : `sudo mkdir -p /etc/apparmor.d/disable`, lien symbolique du profil dans ce dossier, `sudo apparmor_parser -R` sur ce profil, puis rechargement de son propre profil `bwrap` |
| `gh` répondait 401 dans le bac à sable ; `git commit` échouait (le stash de lint-staged butait sur un fichier d'environnement masqué) et `git push` aussi (identifiants demandés à `gh`) | Exclure du bac à sable les seuls `gh pr`, sous des formes exactes ; `git commit` reste dedans ; les push reviennent au porteur (`!`) |
| La revue de sécurité a trouvé deux sorties du bac à sable dans les exclusions larges : `git push --receive-pack='<commande>' <chemin local>`, et `gh config set browser "<commande>"` puis `gh browse` | Exclusions limitées aux formes du cycle d'un ticket ; interdire `--receive-pack`, `--exec`, `gh config set`, `gh browse`, `--web` et les variables (`*EDITOR=`, `*BROWSER=`, `GIT_DIR`, `GIT_CONFIG*`…) |
| Les hooks d'un commit exclu tournent hors du bac à sable, mais lisent une configuration modifiable dedans | D'abord : protéger en écriture `package.json`, `.npmrc`, ESLint, Prettier, gitleaks. Dans le modèle (2026-11-30) : plus aucune commande `git` exclue, la limite restante (fichier nouveau, `node_modules/`) ne pouvait pas être fermée |
| Les hooks git d'un `git commit` ou d'un `git push` exclu exécutent `node_modules` et des tests que l'IA peut modifier | Ne jamais exclure `git commit` ni `git push` du bac à sable |
| `git push origin ticket/x:groupe/…` passait : la règle visait le nom de la branche, pas la cible du refspec | Refuser `git push *:*` et `git push *groupe/*` dans `.claude/settings.json` |
| `sed` permis dans un profil : `sed e` exécute une commande, `sed w` écrit un fichier | Aucun `sed` dans les profils |
| La garde des fusions lisait les fichiers de la PR par `gh pr view` : un garde-fou renommé hors de `.claude/` passait inaperçu, et un arrêt imprévu du script laissait passer la fusion | Fichiers lus par `gh api …/pulls/<n>/files`, ancien nom (`previous_filename`) compris ; `CLAUDE.md` de tout niveau et `.mcp.json` comptés comme garde-fous ; piège `EXIT` qui refuse toute fin sans décision ; `REPO` comparé comme texte |
| Un `gh pr` exclu lit n'importe quel fichier du poste (`--body-file`, `-F`) et vise n'importe quel dépôt (`--repo`) | Dans `ultra`, refuser `--body-file`, `-F`, un autre `--repo` et les substitutions (`$(…)`, `` `…` ``, `<(…)`) sur `gh pr` |
| Règles de refus de `gh pr` par lettres : `*-R*` refusait un corps de PR sous `/tmp/…-Repos-…` (pixel-atelier) ; `* -F *` et `*-R *` laissaient passer `-Fx`, `"-F"`, `-dR` (booléen groupé), une tabulation ou un `\` devant l'option, `gh pr -R x create`, `gh pr new`, `GH_REPO=…` (modèle) | Une option est un mot : `* -R*`, `* "-R*`, `* '-R*`, en tête ; booléens courts groupables refusés (formes longues) ; `\` (écrit `\\` dans la règle), `gh pr -*`, `gh pr new`, `GH_REPO`, `GH_HOST` refusés. Mieux : un hook qui lit les mots (pixel-atelier, `guard-gh-pr.mjs`). Tester les règles comme Claude Code et prouver chacune par un cas qu'elle seule refuse (mutation) |
| Une règle de tabulation (`gh pr *<tab>*`) refusait tout `gh pr` qui a un argument, et la règle `gh pr *\\*` ne refusait qu'un `*` final : Claude Code ramène tabulations et espaces multiples à une espace, dans la règle comme dans la commande, et lit `\*` et `\\` comme des échappements ; le banc du modèle, qui lisait les règles à la lettre, les disait justes. Un saut de ligne refusé empêchait tout corps de PR sur plusieurs lignes (revues de sécurité du report, modèle) | Pas de règle de tabulation ; une barre oblique inverse s'écrit `\\` dans la règle (`\\\\` en JSON) ; pas de refus du saut de ligne (hors guillemets, il termine la commande ; la continuation `\` est refusée). Le banc reprend la comparaison de Claude Code (blancs, échappements, préfixe) et se vérifie lui-même ; une URL de PR, qui impose son dépôt, est refusée comme `-R`, par `*://*/pull*` : `*https://*` refusait aussi la ligne d'attribution d'un corps de PR, et laissait passer `HTTPS://` (comparaison sensible à la casse) |
| `gh pr` gardé par des refus au cas par cas : `gh pr close`, `checkout`, `reopen`, `review --approve`, `comment --delete-last`, `gh co` (nom donné par `gh` à `pr checkout`) et une option avant `pr` (`gh -R x pr …`, `gh -b "a b" pr …`) passaient ; une garde qui lit le texte se fait taire par une commande que le shell fabrique (`g$''h`, `g\` + retour à la ligne + `h`) (pixel-atelier, ticket 053) | Liste fermée : seules `view`, `list`, `status`, `checks`, `diff`, `create`, `edit`, `merge`, `comment` et `review` ; `comment` et `review` en corps de texte, sans approbation ni retouche ; `gh co` et toute option avant la sous-commande refusés. Dans le modèle, par règles (sous-commandes énumérées, à relire à chaque version de `gh`) ; mieux, un hook qui déclenche sur la présence des mots `gh` et `pr` ou `co` et exige `gh pr` en tête (pixel-atelier, `guard-gh-pr.mjs`). En `libre`, gardes et règles arrêtent l'erreur honnête, pas le déguisement : seul le bac à sable (`ultra`) le ferme |
| Une commande exclue mais enchaînée (`git commit … \| tail`) reste dans le bac à sable et échoue | Lancer chaque commande exclue seule |
| La CI locale appelle `gh` depuis un script : sans jeton dans le bac à sable | Le porteur lance la CI et la vérification du statut (`!`) |
| Un hook de garde refusait les commandes dont le texte cite une fusion ou un secret | Écrire ces textes dans un fichier (outil d'écriture), puis `--body-file`, `git commit -F` ou un script. En `ultra`, `--body-file` est refusé : le texte d'une PR qui cite une fusion passe par le porteur |

## Leçons de pixel-atelier : profil libre (2026-12-02)

| Piège vécu | Parade |
| --- | --- |
| En `ultra`, le porteur faisait une dizaine de gestes par ticket (build, push, CI locale, PR, `git pull`, suivi) | Profil `libre`, hors du bac à sable, choisi exprès ; options `fusionMain`, `envoiGroupe` et `zoneSensible` `sans-relecture`, chacune oui ou non (SKILL.md §4) |
| Hors du bac à sable, plus rien n'empêche l'IA d'écrire le réglage du mode autonome ni le profil en place | Les options qui ouvrent `main` et `groupe/*` exigent ces deux fichiers verrouillés (`sudo chattr +i`), lus par `lsattr` ; tout doute vaut « non » |
| Une ancienne copie d'`ultra` dans `settings.local.json` n'avait pas la règle `groupe/*`, déplacée de `settings.json` vers les profils | Les options exigent aussi le profil `libre` en place (`sandbox.enabled` à `false`) ; le porteur recopie son profil après chaque changement des profils |
| `--body-file` permis tel quel aurait publié `.env` dans une PR | `--body-file` limité à un `.md` réel (lien résolu) du projet ou d'un dossier temporaire, jamais sous `.env*` ni `.git` ; sans cette garde, il reste interdit |
| La fusion vers `main` ne lisait pas l'en-tête de la PR du jalon | Jalon sensible par ses fichiers ou par l'en-tête « Zone sensible » ; `sans-relecture` exigé |
| Lancé depuis un worktree, le hook git d'envoi cherchait l'aide dans le worktree | Lire l'aide dans le dépôt principal (`git rev-parse --git-common-dir`) |
| Le verrou n'arrête pas une IA qui réécrit un hook ou place un faux `lsattr` dans le `PATH` | Limite écrite et acceptée par le porteur en choisissant `libre` : les hooks arrêtent les erreurs, pas un contournement |

## Leçons de pixel-atelier : gestes en autonomie (2026-12-04)

| Piège vécu | Parade |
| --- | --- |
| En mode auto, `gh pr create` refusé par le classifieur (« Undermining Oversight »), puis accepté, puis refusé sans motif : `Bash(*)` n'y compte pas | Règle étroite `Bash(gh pr create *)` dans le profil `libre`, résolue avant le classifieur |
| Avec cette règle, une PR serait partie sans question vers upstream après un `gh repo set-default` (seconde revue de sécurité) | `gh repo set-default` refusé ; la garde de `gh pr` exige `origin` seul marqué, son URL, aucun `url.*.insteadOf` ni `GH_REPO` |
| Le classifieur refuse aussi à l'IA d'écrire les règles de permission, même avec l'accord du porteur | Le porteur lance le script de ces règles (`!`) ; l'IA ne contourne pas |
| Le porteur se croyait en « autonomie complète » et recevait des demandes de gestes | Préréglage documenté ; chaque geste demandé cite le réglage qui l'éviterait |
| QCM « d'un bloc ou scinder » en mode `jalon`, pour 13 fichiers dont 1 généré | Découpage = décision automatique ; fichiers générés non comptés ; arrêt seulement si le périmètre produit change |
| Un commit d'environ 8000 fichiers vu par le porteur ; `git add dossier/` passe les refus de `git add -A` | `pre-commit` refuse plus de 500 fichiers indexés ; `pre-push` recompte chaque commit (un `--amend` passait, reproduit en revue) ; exception en préfixe par le porteur |
| Le porteur ne voyait pas qu'une session l'attendait | Hook `Notification` + `notify-send`, push mobile par `/config` ; ni courriel ni service tiers |

## Leçons de pixel-atelier : création d'une branche de jalon (2026-12-04)

| Piège vécu | Parade |
| --- | --- |
| Le porteur créait chaque branche de jalon à la main : un geste par jalon, en autonomie complète | Option `creationJalon` (profil `libre`, avec `envoiGroupe`) : création par l'IA, bornée à une branche **exactement sur le `main` de GitHub**, sans commit en plus |
| Comparer à `origin/main` local : une ref périmée ou déplacée compterait | Lire `main` sur GitHub (`git ls-remote` sur l'URL d'envoi) |
| `ls-remote` suit `url.*.insteadOf`, l'envoi `pushInsteadOf` : deux lignes de `.git/config` faisaient lire le `main` d'un autre dépôt pendant que l'envoi partait vers GitHub (seconde revue de sécurité, reproduit) | Exiger `git ls-remote --get-url <url>` = l'URL d'envoi ; forcer `core.sshCommand`, `http.proxy`, `http.sslVerify` sur la ligne de commande ; limite notée pour les autres réglages écrits exprès |
| Un appel réseau dans un `pre-push`, au milieu de la boucle qui lit les lignes de git sur l'entrée standard | `</dev/null` et `GIT_TERMINAL_PROMPT=0` : ni ligne avalée, ni invite qui bloque |
| La garantie ne couvre que la création : avec `envoiGroupe`, l'IA peut ensuite avancer la branche | Limite écrite ; rendre bloquant le contrôle « départ Semgrep inchangé » hors de `main` si le porteur le veut |
| Modèle : la borne posée dans une garde de Claude Code (PreToolUse) vérifiait le projet, mais l'envoi part du dossier courant de la session : depuis un second clone, un commit de l'IA devenait le départ du jalon (revue du report, reproduit) | La garde exige `cwd` = racine du projet, comme celle de `gh pr` ; la vérification qui compte va dans le hook `pre-push`, qui tourne dans le vrai dépôt |
| Une garde qui lit le texte suppose que `git push -u origin X` envoie `refs/heads/X` vers `refs/heads/X`, rien d'autre : faux avec `remote.origin.push` (rembobinage d'un autre jalon, tag créé), `push.followTags` (un tag part avec la branche), deux `pushurl` (la seconde jamais vérifiée), `push.default` `upstream` (la branche suit `main`) | `pre-push`, ligne par ligne et une fois par URL : même nom des deux côtés (`HEAD` résolue en sa branche, `HEAD` détachée refusée), ni suppression ni envoi forcé, création seule dans l'envoi, URL de `REPO` ; recette `git switch --no-track -c …` |
| `merge-base --is-ancestor` déréférence un tag vers son commit : un tag déplacé en avant passait pour une avance (seconde revue du report, reproduit) | Sous `refs/tags/*`, toute mise à jour d'un tag existant est refusée |
| Avec `push.followTags` (réglage global courant), un tag local partait avec un simple envoi de ticket, et `release.yml` se déclenche sur `v*.*.*` | Toute ref `refs/tags/*` refusée par `pre-push`, sauf `NOUVEAU_TAG=1` en préfixe, posé par le porteur seul, dans son terminal (la garde des envois refuse ce préfixe à l'IA) ; il n'ouvre ni l'envoi forcé ni la suppression d'un tag |
| Un autre clone n'a pas de `pre-push` (`core.hooksPath` est local) : la garde laissait partir un envoi de ticket depuis un dossier sans hook | La garde exige, pour tout envoi, `cwd` = racine du projet et `core.hooksPath` = `scripts/hooks` |
| `zero` écrit en 40 zéros : dans un dépôt sha256, toute création était refusée, et une suppression vue comme autre chose | Empreinte nulle reconnue à toute longueur (`case "$sha" in *[!0]*)`) |
| Entre la lecture de la garde et l'envoi, un processus d'arrière-plan peut déplacer la branche (TOCTOU) | `pre-push` compare l'empreinte réellement envoyée ; ssh sans invite (`BatchMode=yes`) pour ne pas attendre le délai du hook |
| `git send-pack`, `receive-pack` et `http-push` envoient sans le mot de l'envoi et sans `pre-push` (relecture indépendante du report) | La garde des envois les refuse où qu'ils soient cités |
| `gh api -if …/releases` ou `-iX POST` : options courtes groupées que la garde ne lisait pas, une release et son tag créés sans `NOUVEAU_TAG` | Tout groupe d'options à un tiret qui contient `X`, `f` ou `F` compte comme écriture |
| L'URL d'envoi n'était vérifiée qu'à la création d'un jalon : un `pushurl` envoyait un ticket ailleurs | `REPO` rempli, tout envoi part vers ce dépôt sur GitHub, URL d'envoi et URL lue identiques |
| git saute sans rien dire un hook non exécutable, et le hook qui tourne est celui de la copie de travail | La garde exige `scripts/hooks/pre-push` exécutable et `scripts/hooks/` identique à `origin/main` ; un hook changé est envoyé par le porteur |
| Une garde qui lit le texte des commandes : chaque revue en trouvait un nouveau contournement (`$'\147\150'`, `trap`, `git -c alias.x=!…`, programmes qui lancent leurs arguments ; pixel-atelier, ticket 065, neuf revues) | La garder comme fil d'alerte (erreurs, formes simples), limites écrites ; la barrière est hors du texte : jeton `gh` hors de portée de l'IA |

## Leçons de Ki&La : décisions automatiques (2026-11-27)

| Piège vécu | Parade |
| --- | --- |
| Le porteur validait la recommandation de l'IA dans l'immense majorité des cas : chaque question l'interrompait pour rien | Décisions automatiques en mode autonome, notées dans `docs/DECISIONS.md` et relues dans la PR ; décisions réservées toujours posées (SKILL.md §4) |
| Une recommandation fausse passe plus facilement quand personne ne la pose | Contradicteur en lecture seule avant chaque PR ; bilan des décisions annulées en fin de jalon. Sur Ki&La, son premier passage a fait changer une décision et en a fait remonter deux au porteur |
| Les questions faciles à défaire bloquaient des tickets entiers | File du porteur (`docs/QUESTIONS.md`), posée en lot en fin de jalon |
