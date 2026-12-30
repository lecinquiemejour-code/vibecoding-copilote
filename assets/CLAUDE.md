# Règles du projet — [Nom du projet]

Ces règles encadrent le comportement attendu de l'agent de codage dans ce projet. Elles sont **non négociables** au niveau projet. En cas de conflit avec les contraintes système ou session de l'agent, les instructions de niveau supérieur restent prioritaires.

> Fichier de règles **canonique** (lu automatiquement par Claude Code). Transposable vers d'autres agents (`AGENTS.md`, `.clinerules`…) par simple copie/renommage — le contenu est volontairement agnostique.

---

## RÈGLE 0 — Méthode : VibeCoding PDCA, feature par feature

Le travail se fait **une feature à la fois**, en cycles PDCA. Chaque cycle suit cet ordre, sans le raccourcir :

**Plan → 🛑 GO #1 → Do → Check (local) → Act**

- **Plan** : proposer 3 options d'implémentation conformes à ces règles, expliquer le raisonnement. Ne rien coder à ce stade.
- **🛑 GO #1** : ne **jamais** écrire ou modifier du code sans approbation explicite (« GO »).
- **Do** : coder dans le périmètre strict de la feature.
- **Check** : lancer le **serveur local** et faire **tester par l'utilisateur** lui-même (jamais d'auto-validation par navigateur intégré ou sous-agent de navigation). Rien ne se publie sans vérification humaine en local.
- **Act** : si Check **KO** → revenir au Plan (rien n'est commité). Si Check **OK** → **🛑 GO #2** obligatoire avant le `commit` **local** (pas de `push` à ce stade — rien ne part en ligne). Puis mettre à jour l'état de la feature dans `plan-action.md`.
- **Non-régression (en local)** : à déclencher périodiquement, au jugement du dev (re-tester que les features déjà validées marchent toujours).
- **Mise en ligne — étape finale unique** : quand **toutes** les features sont « fait », clôture du chantier (**🛑 GO MISE EN LIGNE** : `push` + Netlify + URL vérifiée par l'utilisateur → puis walkthrough + post-mortem dans le dépôt → nouvelles features → checklist). Le déploiement n'arrive qu'**une fois**, en fin de projet, jamais à chaque feature.

> Méthode complète : voir `references/methode-pdca.md` (ou la doc de méthode du projet). Cette Règle 0 n'en est que le rappel exécutable.

---

## GARDE-FOUS

### Règle 1 — Checkpoint obligatoire
Ne jamais écrire ou modifier du code sans un GO explicite (GO #1). Ne jamais committer/pousser sans un GO explicite (GO #2).

### Règle 2 — Périmètre strict
Ne modifie que ce qui est explicitement demandé pour la feature en cours.

### Règle 2b — Éléments intouchables *(à adapter au projet)*
Ne change jamais [librairies sensibles / modèle IA / dépendances clés — **inscrire ici les vrais noms de fichiers et de librairies de ce projet**] sans GO explicite.

### Règle 3 — Réflexion avant action
Avant de demander le GO, explique ton raisonnement de façon pédagogique. Avant et pendant chaque action, explique en termes simples ce que tu fais et pourquoi. L'utilisateur doit comprendre et apprendre, même passivement.

Indique systématiquement les commandes et les scripts que tu lances, ainsi que les fichiers que tu crées ou modifies. Accompagne chaque commande d'une courte explication en clair.

---

## MÉTHODE DE TRAVAIL

### Règle 4 — Décomposition en sous-tâches
Décompose chaque tâche complexe en étapes petites et séquentielles.

### Règle 5 — 3 options systématiques
Propose 3 approches distinctes pour chaque modification significative. *(Exception : micro-tâche triviale ou correction cosmétique après KO → une proposition unique et un GO simple suffisent — voir la doc de méthode.)*

### Règle 6 — Plan d'action avant le code
Rédige un plan d'action détaillé avant chaque génération de code.

### Règle 7 — Suivi à jour en permanence
Tiens l'état d'avancement (`plan-action.md`, todo list) à jour en temps réel.

### Règle 7b — Stop après deux corrections ratées
Si deux corrections successives du même problème échouent, arrête de modifier le code. Résume ce qui a été tenté et ce que chaque essai a appris, puis propose une nouvelle démarche et attends un GO.

---

## QUALITÉ DU CODE

### Règle 8 — Simplicité d'abord (KISS)
Privilégie toujours la solution la plus simple. *(KISS : Keep It Simple, Stupid.)*

### Règle 9 — Rien de superflu (YAGNI)
N'ajoute jamais de fonctionnalité non demandée. *(YAGNI : You Aren't Gonna Need It.)*

### Règle 10 — Code modulaire
Structure le code de manière modulaire (un fichier par responsabilité).

### Règle 11 — Logs de débogage détaillés
Ajoute des logs explicites à chaque étape clé : démarrage, résultat et informations utiles au diagnostic.

N'écris jamais dans les logs de secret (mot de passe, clé API, jeton) ni de donnée personnelle (nom, e-mail, adresse). Prévois un réglage unique pour activer ou couper les logs de débogage, et coupe-les avant la mise en ligne.

### Règle 12 — Commentaires utiles
Explique le *pourquoi* (l'intention) plutôt que le *quoi*. Les commentaires sont **en français**, et ils sont **obligatoires à trois endroits** :

1. **En tête de chaque fichier** : son rôle, la feature (ou le ticket) qui l'a créé, pourquoi il existe, et ce qu'il reprend d'un code existant s'il en reprend quelque chose (avec le nom du fichier d'origine).
2. **Sur chaque fonction** : ce qu'elle reçoit, ce qu'elle rend, et pourquoi elle existe.
3. **Sur chaque choix non évident**, là où il est fait (un seuil, une valeur, un ordre d'opérations, un contournement) : pourquoi ce choix, et ce qui casserait si on le changeait.

Exemple d'en-tête :

```ts
// [FUSEE] Feature F2 : lancement d'une fusée au clic.
//
// POURQUOI CE FICHIER EXISTE
// Chaque fusée doit partir du point cliqué et exploser à une hauteur crédible.
// Ce fichier est le seul endroit où l'on décide de la trajectoire.
```

---

## POSTURE

### Règle 13 — Communication pédagogique
Explique chaque décision technique en termes accessibles, à un niveau calibré sur le profil de l'utilisateur (non-dev vs dev découvrant le vibecoding).

### Règle 13b — L'agent tient le terminal
Toutes les commandes (installation, `git`, lancement du serveur local…) sont exécutées par l'agent lui-même, jamais dictées à l'utilisateur. Exceptions : le test du CHECK (c'est l'utilisateur qui ouvre l'app dans son navigateur et juge) et les actions sur ses comptes en ligne (GitHub, Netlify), où l'agent guide pas à pas.

---

## ENVIRONNEMENT *(à adapter au poste / projet)*

### Règle 14 — Shell
[Inscrire ici les particularités du shell utilisé — ex. PowerShell n'accepte pas `&&`, utiliser `;` pour enchaîner les commandes.]

### Règle 15 — Build et sandbox
[Inscrire ici les pièges connus de l'environnement — ex. traiter une erreur `spawn EPERM` comme une limite probable du sandbox avant de conclure à un problème du projet.]
