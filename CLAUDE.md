# Règles du dépôt

Faits et décisions propres à ce dépôt. À mettre à jour dans la minute qui suit chaque décision.

## Le projet (à remplir)
- Ce que l'on construit, pour qui, et la date de rendu.
- L'équipe : qui fait quoi, qui détient les accès.
- Le dépôt : un seul tronc. Le harnais attend le produit web dans `track1/` (npm) et le projet Python dans `track2/` (uv) ; l'un ou l'autre peut manquer. `data/` : données locales, jamais commitées. `demo/SCRIPT.md` : le script de démo. `reports/` : rapports d'agents. `docs/` : mode d'emploi de l'équipe, `docs/adr/` (s'il existe).
- Une maquette devient le produit ou s'arrête : jamais deux versions en parallèle.

## Règles de construction (non négociables, appliquées par les hooks)
1. **Tout passe par un ticket.** Un lot = un ticket GitHub (modèle « Lot ») + une branche `lot/<nom>` + des dossiers autorisés + une commande de vérification + une étape de `demo/SCRIPT.md`. Le garde-fou refuse le code sur `main`, sans ticket, ou dans le dossier d'un autre lot.
2. **« Fini » = vérification verte collée.** `node tools/verif.mjs` doit passer ; le hook de fin de réponse renvoie toute réponse qui annonce un résultat sans sortie de commande. Non vérifié = non fusionné.
3. **Le script de démo est le critère unique.** Une tâche qui ne sert aucune étape de `demo/SCRIPT.md` est coupée, pas faite. Dès le premier lot fusionné, le script est joué en entier dans un vrai navigateur à chaque fusion. Il est gelé à mi-parcours : ensuite un changement remplace une étape, il n'en ajoute pas.
4. **Un besoin sur un autre lot = un commentaire sur son ticket**, jamais une modification de son code. Les coutures (interfaces entre lots) sont écrites dans le ticket avant de coder.
5. **Modèles** : tout sous-agent tourne en Opus, et chaque lancement nomme son modèle.
6. **Secrets** : tout vient de `.env` (jamais lu, jamais commité, jamais collé dans le chat). `tools/preparer.mjs` crée `.env` (outillage) et `track1/.env` (clés de l'application) depuis leurs modèles `.env.example`.
7. **Un commit par lot terminé**, message en français ; on rejoint `main` seulement par `tools/fusionner.mjs` (vérification verte obligatoire). Pas de push forcé.
8. **Français clair** dans les tickets, commentaires, commits et rapports ; identifiants de code en anglais dans `track1/`, en français dans `track2/`. Chaque terme technique est expliqué à sa première apparition. Vocabulaire : `GLOSSARY.md`.
9. **Aucune donnée dans git** : ni dataset, ni embeddings, ni modèle entraîné, ni CSV de soumission, ni fichier de plus de 2 Mo.

## Boucle de travail d'un orchestrateur
1. Au début de session, le hook affiche la frontière (tickets prêts), les tickets en cours et les nouveaux commentaires. Prends un ticket prêt : `gh issue edit <n> --add-label in-progress --remove-label ready-for-agent --add-assignee @me`, puis `git switch -c lot/<nom>` depuis `main` à jour.
2. Lis le ticket, `GLOSSARY.md`, `docs/adr/` (s'il existe). Découpe en morceaux indépendants et lance un sous-agent Opus par morceau, en parallèle, chacun dans son worktree (`implement-spec` pour un spec entier ; `implement` pour un ticket seul ; `tdd` seulement aux coutures nommées dans le ticket).
3. Coche chaque critère du ticket dès qu'il passe, avec la sortie de commande en commentaire.
4. `node tools/verif.mjs` vert → `code-review` une fois (une seule passe de correction) → PR avec le skill `pr` (captures du parcours de démo + sortie de vérification) → `node tools/fusionner.mjs` qui fusionne dans `main`, pose `done` et ferme le ticket.
5. Si tu bloques plus de 15 min sur une décision qui n'est pas la tienne (design, produit, fournisseur, argent) : étiquette `bloque`, commentaire qui dit quoi, et prends un autre ticket.

## Agent skills (skills Pocock copiés dans `.claude/skills/`, aucun plugin à installer)
### Issue tracker
GitHub Issues du dépôt, via `gh`. Voir `docs/agents/issue-tracker.md`.
### Domain docs
Contexte unique : `GLOSSARY.md` à la racine et `docs/adr/`. Voir `docs/agents/domain.md`.
### Standards de code
`CODING_STANDARDS.md`, lu par la revue, pas par l'implémenteur.

## Décisions
Tenir un journal daté des décisions dans `docs/decisions.md` (on ajoute en bas).
