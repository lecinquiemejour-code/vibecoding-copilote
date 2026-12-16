# VibeCoding Copilote

Un skill **pédagogique** pour Claude : il pilote tout le développement d'une
application assistée par IA à partir d'un PRD, en suivant la méthode
**VibeCoding PDCA** (Le Cinquième Jour) — cadrage en dialogue (architecture,
découpage, plan d'action), puis construction *feature par feature* avec une
**validation humaine à chaque étape** (les « GO »), jusqu'à la mise en ligne et
le bilan.

> Point d'entrée : un **PRD**. S'il existe déjà (par ex. créé avec le skill
> compagnon `vibecoding-prd`), le copilote part de lui ; sinon, il commence par
> le **co-construire en dialogue** grâce au parcours d'élaboration embarqué
> (`references/prd/`), puis enchaîne sur le cadrage.

## ⬇️ Télécharger le skill

1. Sur la page d'accueil de ce dépôt GitHub, cliquez sur le bouton vert **`<> Code`**.
2. Cliquez sur **`Download ZIP`**.

*(Note : le fichier `.zip` s'utilise tel quel, sans l'extraire vous-même : package à téléverser pour l'app Claude et Claude Desktop, fichier à déposer à la racine du projet pour un IDE de Vibecoding — c'est l'agent qui l'extraira. Voir **Installation**).*

## Contenu du dépôt

- `SKILL.md` — l'orchestrateur : posture, phases (cadrage → construction → clôture) et les trois GO.
- `references/methode-pdca.md` — la méthode VibeCoding PDCA en détail (source unique de vérité).
- `references/prd/` — le parcours d'élaboration du PRD (`elaboration-prd.md` + support de cours `tuteur-PRD-L5J.md`), déroulé par le copilote quand le projet n'a pas encore de PRD.
- `references/templates/` — les gabarits des documents produits : `archi-stack.md`, `fdd.md`, `plan-action.md`, `walkthrough.md`, `post-mortem.md`.
- `assets/CLAUDE.md` — le gabarit de règles (Règle 0 / garde-fous) déposé à la racine du projet.

## Installation

### Dans l'app Claude (claude.ai) et Claude Desktop

1. Téléchargez le fichier ZIP du dépôt (voir **Télécharger le skill** ci-dessus).
2. Dans Claude, allez dans **Customize** (Personnaliser) → **Skills** (Compétences) → **« + »** → **« + Create skill »** (Créer une compétence) → **« Upload a skill »** (Importer une compétence).
3. Téléversez le fichier `.zip` téléchargé.
4. Activez le skill (toggle sur **ON**).
5. **Claude Desktop :** Si vous utilisez l'application de bureau, il peut être nécessaire de **quitter complètement et relancer Claude Desktop** pour que le nouveau skill soit visible et actif.

> Prérequis : l'**exécution de code** doit être activée dans vos préférences (Settings → Capabilities).

### Dans un IDE de Vibecoding (Claude Code, Cursor, Antigravity…)

1. Téléchargez le fichier ZIP du dépôt (voir **Télécharger le skill** ci-dessus).
2. Déposez le fichier `.zip` tel quel **à la racine de votre dossier de projet** — sans l'extraire : c'est l'agent qui s'en chargera.
3. Ouvrez le dossier du projet dans votre agent, puis collez le **prompt de démarrage** (ou de **reprise**) ci-dessous.

## Démarrer ou reprendre un projet

### Démarrage d'un projet neuf

Collez ce prompt dans l'agent, tel quel :

```text
Le skill VibeCoding Copilote est à la racine de ce projet, sous forme de
ZIP (extrais-le dans son propre dossier) ou de dossier déjà extrait.
Lis son `SKILL.md` et déroule-le fidèlement, en commençant par la Phase 0.
```

### Reprise d'un projet déjà entamé (avec la méthode)

Le contexte de l'agent s'efface entre deux sessions, mais les documents de
cadrage persistent — c'est le `plan-action.md` qui fait foi. Pour reprendre
le chantier, collez ce prompt :

```text
Ce projet est déjà en cours et suit la méthode VibeCoding PDCA.
Le skill VibeCoding Copilote est à la racine, sous forme de ZIP
(extrais-le dans son propre dossier) ou de dossier déjà extrait.
Lis son `SKILL.md` — en particulier la section « Reprise de session » —
et reprends le chantier là où il s'est arrêté.
```

## La méthode en bref

VibeCoding est une méthode de développement assisté par IA fondée sur la boucle
**PDCA** (Plan-Do-Check-Act) et la **validation humaine** à chaque étape :

- **PRD — le point de départ.** Le copilote part de votre PRD (le *quoi* de l'app, avant tout code). Vous n'en avez pas ? Il vous interviewe pour le co-construire — mini-cours puis 7 briques, ~15 min — et enchaîne ensuite. Il ne l'invente jamais seul, et rien ne se code tant qu'il n'est pas validé.
- **Cadrage** — à partir du PRD validé, on co-construit en dialogue l'architecture & la stack, le découpage en features (FDD) et le plan d'action. Chaque document est validé un par un.
- **Construction** — on bâtit l'app **une feature à la fois**, avec **trois portes** : **GO #1** (autoriser l'écriture du code), **GO #2** (autoriser le commit local), **GO MISE EN LIGNE** (l'unique publication, en fin de projet).
- **Le test, c'est l'humain** — à chaque feature, l'agent lance le **serveur local** et c'est *vous* qui validez dans votre navigateur ; l'agent ne s'auto-valide jamais.
- **Clôture** — mise en ligne (Netlify), `walkthrough`, `post-mortem`, puis pistes pour aller plus loin.

## Sécurité

Un skill peut, en principe, faire exécuter du code par Claude. **Relisez toujours
le contenu d'un skill avant de l'activer.** Celui-ci ne contient que du
**Markdown** — aucun script ni dépendance. En usage, c'est l'agent qui écrit du
code et lance des commandes (serveur local, `git`) dans *votre* projet — mais
toujours après votre accord explicite (les GO), jamais de lui-même.

## Auteur, licence & usage

Créé par [Jean Noël Lefebvre (L5J)](https://cv-jean-noel.netlify.app/) — © Jean Noël Lefebvre, Le Cinquième Jour.

[![Licence : CC BY-NC-SA 4.0](https://img.shields.io/badge/Licence-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr)

Ce skill (méthode, gabarits et documentation) est publié sous licence [Creative Commons Attribution - Pas d'Utilisation Commerciale - Partage dans les Mêmes Conditions 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr) :

- **Usage non commercial** (personnel, éducatif, associatif) : **libre** — utilisez, copiez, adaptez et rediffusez, à condition de **créditer l'auteur** et de **partager vos adaptations sous la même licence**.
- **Usage commercial** (formation facturée, prestation, intégration à une offre payante…) : soumis à une **licence commerciale séparée** — contactez **Le Cinquième Jour** : <lecinquiemejour@gmail.com>.

Texte complet de la licence : voir [LICENSE](LICENSE).

## À propos de l'auteur

<!-- Tableau HTML : GitHub ignore le CSS dans les README, le tableau est le seul moyen de placer la photo à côté du texte. -->
<table>
  <tr>
    <td width="170" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/lecinquiemejour-code/lecinquiemejour-code/main/assets/jean-noel-lefebvre-rond.png" width="130" alt="Portrait de Jean-Noël Lefebvre"><br>
      <sub>Lyon · France</sub>
    </td>
    <td valign="top">
      <h3><a href="https://cv-jean-noel.netlify.app/">Jean-Noël Lefebvre</a></h3>
      <p><strong>Développeur &amp; formateur en IA générative</strong></p>
      <p>De l'électronique embarquée aux agents IA, mon fil conducteur reste le même : comprendre un besoin, concevoir un outil utile et rendre la technologie accessible.</p>
      <p>Mon parcours associe plus de 35 ans de R&amp;D, d'innovation et de transmission. Aujourd'hui, j'exerce en freelance sous le nom <strong>Le Cinquième Jour</strong>, avec deux activités : je développe des solutions agentiques (agents, RAG…), et je forme à l'IA générative et au développement assisté par IA.</p>
      <p><code>Électronique &amp; logiciel embarqué</code> <code>Agents IA &amp; RAG</code> <code>Formation &amp; pédagogie</code></p>
      <p><a href="https://cv-jean-noel.netlify.app/"><strong>Découvrir mon CV interactif</strong></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/jnlootsidebox/">Me retrouver sur LinkedIn</a></p>
    </td>
  </tr>
</table>
