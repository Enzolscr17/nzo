# DATA-CATCHER

**Chaque prompt a un prix. La Terre le paie.**

Data-Catcher est une expérience critique et spéculative qui rend visible le coût invisible de l'intelligence artificielle. À travers une interface immersive, une planète s'assombrit progressivement sous le poids des requêtes IA. Les lumières des villes s'éteignent. L'énergie est aspirée.

> Ce n'est pas une mesure scientifique — c'est un miroir poétique de notre dépendance technologique.

---

## Démo

L'utilisateur tape une question dans une interface façon ChatGPT. L'écran bascule vers un monde sombre : une planète pixel-art tourne lentement dans l'espace. Chaque requête consomme de l'énergie. Les lumières s'éteignent. Le compteur monte. Jusqu'au blackout.

---

## Stack technique

| Composant | Techno | Rôle |
|-----------|--------|------|
| Front | HTML / CSS / JS (vanilla) | Interface, planète canvas, compteurs |
| API IA | Groq (LLaMA 3.1) | Génération de réponses |
| Orchestration | n8n (optionnel) | Workflow webhook → API IA |
| Données | `scenes.json` / `fallback.json` | Scènes scénarisées + fallback offline |

---

## Structure du repo

```
DATA-CATCHER/
├── index.html              ← Interface principale (tout-en-un)
├── data/
│   ├── scenes.json         ← 5 scènes avec métriques et prompts
│   └── fallback.json       ← Textes pré-générés (mode offline)
├── n8n/
│   └── n8n-workflow.json   ← Workflow n8n (Gemini, adaptable)
├── docs/
│   └── PROJECT.md          ← Dossier projet complet
├── assets/                 ← Images de fond (à générer)
├── .env.example            ← Variables d'environnement
└── .gitignore
```

---

## Installation

### 1. Cloner le repo

```bash
git clone https://github.com/TON_USERNAME/DATA-CATCHER.git
cd DATA-CATCHER
```

### 2. Ajouter ta clé API

Ouvre `index.html` et remplace la ligne :

```js
const GROQ_API_KEY = 'YOUR_GROQ_API_KEY_HERE';
```

par ta vraie clé Groq (ou adapte pour OpenAI / Claude).

### 3. Lancer

Ouvre `index.html` dans un navigateur. C'est tout.

> Pour un serveur local (éviter les problèmes CORS) :
> ```bash
> npx serve .
> ```

### 4. (Optionnel) n8n

Si tu veux utiliser le workflow n8n pour la génération IA :

1. Installe n8n : `npx n8n`
2. Importe `n8n/n8n-workflow.json`
3. Configure ta clé API Gemini/Claude dans les credentials n8n
4. Le front POST vers `http://localhost:5678/webhook/datacatcher`

---

## Concept

### Problématique
Comment rendre tangible et émotionnellement perceptible le coût énergétique invisible de l'IA générative ?

### Direction artistique
- **Esthétique** : dystopie élégante, cinématographique
- **Références** : *Blade Runner 2049*, *Interstellar*, documentaires d'Adam Curtis
- **Palette** : noir profond `#07070c`, cyan `#00d4ff`, ambre `#ff6b35`, rouge `#ff1744`
- **Typo** : Space Mono, JetBrains Mono, Instrument Serif

### Hypothèses de calcul
- 1 requête IA ≈ 0.01 kWh (sources : IEA, Strubell et al., Patterson et al.)
- 1 foyer moyen ≈ 1.2 kW
- Ces chiffres sont des ordres de grandeur volontairement dramatisés pour l'effet narratif

---

## Crédits

Projet réalisé par **Nzo** dans le cadre du Master Digital Design & Creative Technologies — ESD Paris.

---

## Licence

Ce projet est un objet de design critique à vocation artistique et éducative.
