# ConjugoPro 📚

> Generateur d'exercices de conjugaison pour le Primaire Marocain
> Propulse par **OpenRouter x Claude** — 100% Gratuit

---

## Fonctionnalites

- ✏️ **5 types d'exercices** : Conjugaison libre, Choix multiples, Remplir les blancs, Relier, Vrai/Faux
- 🎓 **6 niveaux** : 1ere a 6eme annee Primaire Marocain
- 🌍 **Contexte marocain** : phrases liees a la vie quotidienne au Maroc
- 🖨️ **Impression A4** directe depuis le navigateur
- 🌙 **Mode sombre / clair**
- 🆓 **Gratuit** via OpenRouter API

---

## Installation & Lancement

### Option 1 — Ouverture directe (sans installation)

Ouvrez simplement `index.html` dans votre navigateur. C'est tout !

### Option 2 — Avec Node.js (serveur local)

```bash
# 1. Installer les dependances
npm install

# 2. Lancer le serveur de developpement
npm run dev

# 3. Ou lancer un serveur de preview
npm start
```

Puis ouvrez : http://localhost:3000

---

## Configuration

L'API Key OpenRouter est deja incluse dans le fichier `index.html`.

Pour changer la cle API, modifiez la variable dans `index.html` :

```javascript
var API_KEY = 'sk-or-v1-VOTRE_CLE_ICI';
```

Pour changer le modele Claude (plus rapide / plus performant) :

```javascript
model: 'anthropic/claude-3.5-haiku'      // Rapide et gratuit
model: 'anthropic/claude-3.5-sonnet'     // Plus puissant
model: 'anthropic/claude-opus-4'         // Le plus avance
```

---

## Structure du Projet

```
conjugopro/
├── index.html       <- Application complete (HTML + CSS + JS)
├── package.json     <- Configuration Node.js
└── README.md        <- Ce fichier
```

---

## Utilisation

1. **Ouvrir** `index.html` dans un navigateur
2. **Saisir** le nom de l'eleve
3. **Ecrire** la lecon ou les verbes cibles
4. **Choisir** le niveau scolaire (1 a 6eme annee)
5. **Cliquer** sur "Generer mes Exercices !"
6. **Imprimer** en A4 si necessaire

---

## Technologies

| Technologie | Role |
|---|---|
| HTML5 / CSS3 / JS | Interface complete (zero dependance) |
| OpenRouter API | Passerelle vers Claude |
| Claude 3.5 Haiku | Generation des exercices |
| Google Fonts (Montserrat, Nunito) | Typographie |

---

## Licence

MIT — Libre d'utilisation, de modification et de distribution.
