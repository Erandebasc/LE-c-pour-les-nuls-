# 🎯 C Trainer — TI202 (Structures de données et Programmation 1)

App d'entraînement interactive pour réviser un exam. Un seul fichier `index.html`, rien à installer.

> Ce README est un **template réutilisable**. Pour créer la même app pour une autre matière, voir la section [Pour Claude](#-pour-claude--instructions-de-reproduction) tout en bas.

---

## 📂 Structure du dossier

```
EFREI/
└── C/                  ← cette matière
    ├── index.html      ← l'app (double-clic pour l'ouvrir)
    ├── README.md       ← ce fichier
    └── fichiers/       ← (optionnel) tes PDF sources : cours, TD, examens
```
*(Pour l'instant tes PDF sont à la racine de `C/`. Tu peux les ranger dans un sous-dossier `fichiers/` si tu veux faire le ménage — ça ne change rien à l'app.)*

---

## 👋 Pour Eran — comment utiliser l'app

### Ouvrir l'app
- **Le plus simple :** double-clic sur `index.html` → ça s'ouvre dans ton navigateur.
- **Dans VSCode (recommandé) :** clic droit sur `index.html` → *Open with Live Server* (extension Live Server). Ça recharge tout seul.
- ⚠️ **Il faut Internet** pour que le bouton "Compiler & Exécuter" marche (le code est envoyé à un compilateur en ligne gratuit). Le reste (énoncés, indices, solutions, mémo) marche hors ligne.

### Les 4 modes (en haut)
| Mode | À quoi ça sert |
|------|----------------|
| 🎯 **Entraînement** | Le cœur : tu choisis un exo à gauche, tu codes, tu testes. |
| 📋 **Mémo** | La fiche récap' de tout le C essentiel + les pièges. À lire avant l'exam. |
| 📊 **Tableau de bord** | Ta progression, tes points faibles, l'historique de tes sessions. |
| ⏱️ **Mode Exam** | Examen blanc : 2h chrono, exos mélangés, **zéro indice**. |

### Le mode Entraînement
1. **Choisis un exo** dans la liste de gauche (filtre par thème, par source — TD3, Exam blanc… — ou par mot-clé).
2. **Lis l'énoncé**, puis écris ton code dans la zone "Ton code".
3. Si l'exo lit des entrées (`scanf`), remplis la case **"Entrée standard (stdin)"** (ex : `5 3`).
4. Clique **▶ Compiler & Exécuter** → la sortie s'affiche en dessous.
5. Bloqué ? Déroule les **indices** un par un (💡 Indice 1 → 2 → 3). Le 3ème te met quasiment sur la solution.
6. Toujours bloqué ? **✅ Voir la réponse** → solution commentée + explication. Tu peux la charger dans l'éditeur.

### Marquer un exo "à revoir" et le retrouver
- Sur un exo, clique **☆ À revoir** → il se marque d'une ⭐.
- Pour ne voir QUE ces exos : coche **"⭐ Seulement à revoir"** dans les filtres à gauche.
- Quand tu le maîtrises, clique **Marquer comme fait** (✓ vert) → ça remplit ta barre de progression.

### Le compilateur intégré
- Bouton **▶ Compiler & Exécuter** : ton code est compilé avec `gcc` et exécuté en ligne (API **Wandbox**, gratuit, sans compte).
- Les **erreurs de compilation** s'affichent en rouge (lis-les, elles disent la ligne !).
- Pour les programmes avec `scanf` : mets les valeurs dans **stdin** (une valeur par espace ou par ligne).

### Ta progression est sauvegardée
Tout (ton code, les "fait", les "à revoir", l'historique exam) est gardé dans **ton navigateur** (localStorage). Si tu rouvres le fichier plus tard, tu retrouves tout. *(Vider le cache du navigateur efface la progression.)*

---

## 🛠️ Choix techniques (et comment les modifier)

- **Un seul fichier `index.html`** : HTML + CSS + JS embarqués. Zéro dépendance, zéro build, marche par double-clic.
- **Compilateur : API Wandbox** (`https://wandbox.org/api/compile.json`). Gratuit, pas de clé, CORS ouvert (`*`) donc marche même en `file://`. On envoie `{ code, compiler: "gcc-13.2.0-c", stdin, options: "warning" }`.
  - *Changer de langage ?* Modifie `compiler` dans la fonction `runCode()` (cherche `wandbox.org`). Liste des compilos : `https://wandbox.org/api/list.json` (ex C++ → `gcc-13.2.0`, Python → `cpython-3.x.x`).
  - *Wandbox en panne ?* C'est le seul point qui demande Internet. Le reste (énoncés, indices, mémo) marche offline. Alternative possible : API Piston `emkc.org` (mais elle renvoyait des 401 en juin 2026).
- **Données d'exercices** : tableau JS `EX` en haut du `<script>`. Chaque exo = un objet :
  ```js
  { id, theme, source, diff (1-3), title,
    enonce: "HTML", starter: "code de départ",
    hints: ["i1","i2","i3"], solution: "code complet",
    explanation: "HTML", stdin: "entrées par défaut" (optionnel) }
  ```
  Pour **ajouter un exo** : copie un objet existant, change les champs. Pour **ajouter un thème** : ajoute une entrée dans l'objet `THEMES`.
- **Sauvegarde** : `localStorage` sous la clé `ctrainer_ti202_v1`.

---

## 🤖 Pour Claude — instructions de reproduction

> Eran, pour créer la même app pour une **autre matière**, ouvre Claude Code dans `EFREI/`, dépose tes PDF (cours, TD, examens) dans un nouveau dossier `EFREI/[MATIERE]/`, et colle le prompt ci-dessous en remplaçant les `[PLACEHOLDERS]`.

### Prompt à copier-coller

```
Tu es mon coach exam personnel. Crée-moi une app de révision pour mon exam de [MATIERE].

PROFIL : [PROFIL ETUDIANT — ex : "je m'appelle Eran, L1, je me concentre
difficilement, j'ai besoin de sessions courtes (40 min max), de visuel,
d'interactif, et qu'on me parle comme à un pote"].
NIVEAU : [NIVEAU — ex : L1 EFREI].

Mes fichiers sources (cours, TD, anciens examens, ma copie) sont dans
EFREI/[MATIERE]/. Lis-les TOUS d'abord.

Reproduis EXACTEMENT le système décrit dans EFREI/C/README.md :
- un seul fichier EFREI/[MATIERE]/index.html, self-contained (HTML+CSS+JS),
  même design sombre, mêmes 4 modes : Entraînement, Mémo, Tableau de bord,
  Mode Exam.
- Mode entraînement : énoncé + éditeur de code + compilateur intégré + 3 indices
  progressifs (cachés) + "Voir la réponse" (cachée par défaut) + filtres
  (thème, source) + barre de progression + "à revoir" + sauvegarde localStorage.
- Mode exam : timer, exos mélangés, zéro indice. Mode dashboard : score par
  thème + points faibles. Mode mémo : fiche visuelle scannable.
- Remplis la base d'exercices `EX` avec TOUT le contenu de mes fichiers
  (chaque TD, chaque ancien exam), avec énoncés fidèles, indices progressifs,
  solutions complètes et explications.
- Compilateur : API Wandbox (https://wandbox.org/api/compile.json), compilateur
  adapté à [MATIERE] (change `compiler` dans runCode si ce n'est pas du C).
  Si la matière n'a pas de code à exécuter (maths, théorie…), remplace l'éditeur
  par une zone de réponse libre + auto-correction par révélation.
- Recopie aussi ce README.md dans EFREI/[MATIERE]/ en adaptant le nom de matière.

Avant de coder : fais-moi un état des lieux honnête + un plan de révision
jour par jour avec des sessions courtes et des PAUSES obligatoires, jusqu'à
[DATE OBJECTIF].
```

### Placeholders à remplir
| Placeholder | Exemple |
|-------------|---------|
| `[MATIERE]` | `Maths`, `Algo`, `Java`, `Réseaux`… (= nom du dossier) |
| `[NIVEAU]` | `L1 EFREI`, `L2`… |
| `[PROFIL ETUDIANT]` | tes contraintes d'apprentissage (concentration, format, ton) |
| `[DATE OBJECTIF]` | `samedi soir`, `la veille de l'exam`… |

### Notes techniques pour la repro
- **API utilisée : Wandbox** (`wandbox.org/api/compile.json`) — choisie car gratuite, sans clé API, CORS ouvert (marche en `file://`), supporte gcc/clang et plein d'autres langages. C'est ce qui permet de compiler/exécuter le code directement dans la page sans backend. *(Piston/emkc renvoyait des 401 en juin 2026, d'où le choix de Wandbox.)*
- Pour une matière **sans code exécutable**, garder toute la structure (modes, indices, dashboard) mais remplacer le bloc éditeur+Piston par une zone de réponse texte ou QCM.
- Garder le **localStorage** mais changer la clé (`ctrainer_[matiere]_v1`) pour ne pas mélanger les progressions entre matières.

---

*Fait pour Eran — bon courage pour lundi. 💪*
