# DATA-CATCHER — Dossier Projet Complet

---

## 1. RECOMMANDATION PRINCIPALE

**Version recommandée : hybride scénarisée avec appel IA live.**

Le front affiche 5 scènes pré-écrites (JSON local). Pour chaque scène, un appel n8n déclenche une vraie génération de texte via l'API Claude ou OpenAI. Les images de fond sont pré-générées (pas de dépendance réseau critique). Si le réseau tombe, le front bascule automatiquement sur des textes pré-générés stockés en local.

Pourquoi :
- La version 100 % live (estimation temps réel du trafic mondial IA) est infaisable proprement — il n'existe aucune API publique donnant le volume mondial de requêtes IA en temps réel.
- La version 100 % fixe est trop passive — on perd la présence réelle de l'IA.
- L'hybride garde le meilleur des deux : narration maîtrisée + vraie génération IA + fallback solide.

**Version bonus (si tu as le temps)** : ajouter un mode "live" où l'utilisateur tape son propre prompt, et le système calcule / affiche l'impact énergétique de cette requête en temps réel.

---

## 2. CONCEPT PRÊT À PRÉSENTER

### Titre
**DATA-CATCHER**

### Sous-titre
*Chaque prompt a un prix. La Terre le paie.*

### Pitch court (30 sec)
Data-Catcher est une expérience critique et spéculative qui rend visible le coût invisible de l'intelligence artificielle. À travers cinq scènes, une planète s'assombrit progressivement sous le poids des requêtes IA. Les lumières des villes s'éteignent. L'énergie est aspirée. Ce n'est pas une mesure scientifique — c'est un miroir poétique de notre dépendance technologique.

### Problématique
Comment rendre tangible et émotionnellement perceptible le coût énergétique invisible de l'IA générative, à une époque où chaque interaction numérique a une empreinte écologique ?

### Intention artistique
Data-Catcher emprunte au cinéma dystopique et à la data-art pour créer une expérience contemplative et critique. L'esthétique est sombre, cinématographique, élégante — pas alarmiste. On ne cherche pas à culpabiliser, mais à rendre visible. La planète qui s'éteint est une métaphore visuelle directe : l'énergie consommée par l'IA est de l'énergie retirée au monde.

### Description de l'expérience utilisateur
L'utilisateur ouvre une page web sombre. Une planète lumineuse flotte au centre. Un compteur affiche le nombre estimé de requêtes IA. En appuyant sur "Scène suivante" (ou en laissant la lecture automatique), les requêtes augmentent, l'énergie monte, et les lumières de la planète s'éteignent progressivement. Un texte critique, généré en temps réel par une IA, commente chaque étape. La dernière scène propose une ouverture — un geste de réparation.

### Note méthodologique
> Ce projet repose sur des estimations et des hypothèses explicites, et non sur une mesure scientifique absolue. Les données de consommation énergétique sont extrapolées à partir de publications académiques et de rapports industriels (IEA, Strubell et al., Patterson et al.). Les scènes sont scénarisées pour créer une montée dramatique cohérente. L'objectif n'est pas la précision quantitative mais la lisibilité critique d'un phénomène invisible.

### Version oral (jury)
« Data-Catcher, c'est un dispositif spéculatif qui pose une question simple : et si on pouvait voir l'énergie que l'IA consomme ? Le projet prend un flux estimé de requêtes IA — basé sur des hypothèses transparentes — et le traduit visuellement : une planète dont les lumières s'éteignent au fur et à mesure que les prompts s'accumulent. Ce n'est pas un outil de mesure scientifique, c'est une expérience critique. Le texte qui accompagne chaque scène est lui-même généré par une IA — ce qui crée une boucle : l'IA raconte sa propre empreinte. Techniquement, le projet combine un front local, un workflow n8n, et des APIs IA. Artistiquement, il s'inscrit dans une esthétique dystopique élégante, inspirée du cinéma de science-fiction. »

---

## 3. ARCHITECTURE TECHNIQUE

```
┌─────────────────┐     HTTP POST      ┌──────────────┐     API call     ┌─────────────┐
│   Front HTML     │ ──────────────────▶│   n8n local  │ ───────────────▶│  Claude API  │
│   (navigateur)   │ ◀──────────────────│  (webhook)   │ ◀───────────────│  ou OpenAI   │
└─────────────────┘     JSON response   └──────────────┘                 └─────────────┘
        │                                                                        
        │ fallback                                                               
        ▼                                                                        
┌─────────────────┐                                                              
│  scenes.json    │  ← données locales                                           
│  fallback.json  │  ← textes pré-générés                                        
│  assets/        │  ← images pré-générées                                       
└─────────────────┘                                                              
```

**Composants :**

| Composant | Techno | Rôle |
|-----------|--------|------|
| Front | HTML/CSS/JS pur | Interface, visualisation planète, compteurs |
| n8n | n8n local (Docker ou desktop) | Orchestration, appels API |
| API IA texte | Claude API (ou OpenAI) | Génération de texte critique/poétique |
| Données | scenes.json | 5 scènes scénarisées avec toutes les métriques |
| Fallback | fallback.json | Textes pré-générés pour mode hors-ligne |
| Assets | images PNG/WebP | Fonds pré-générés via Midjourney/DALL-E |

**Communication :**
1. Le front charge `scenes.json` au démarrage
2. À chaque scène, le front POST vers `http://localhost:5678/webhook/datacatcher` avec `{ sceneId, narrative_prompt }`
3. n8n reçoit, appelle l'API Claude, renvoie `{ generated_text }` au front
4. Si n8n ne répond pas (timeout 5s), le front affiche le texte de `fallback.json`

---

## 4. PLAN D'ACTION

### Phase 1 — Cadrage (1 jour)
- [x] Définir le concept → ce document
- [x] Valider l'architecture technique
- [ ] Installer n8n en local (`npx n8n` ou Docker)
- [ ] Obtenir une clé API (Claude ou OpenAI)

### Phase 2 — Contenu & Data (1 jour)
- [ ] Finaliser le JSON des 5 scènes (fourni ci-dessous)
- [ ] Générer les images de fond (Midjourney, DALL-E, ou Leonardo)
- [ ] Générer les textes fallback en lançant les prompts manuellement
- [ ] Stocker tout dans le dossier du projet
- **Piège** : ne pas passer 3 jours sur les images. 5 images suffisent.

### Phase 3 — Front-end (2 jours)
- [ ] Créer la page HTML avec la planète SVG
- [ ] Implémenter le système de scènes (chargement JSON, navigation)
- [ ] Ajouter les compteurs animés
- [ ] Ajouter les transitions de blackout sur la planète
- [ ] Intégrer le texte généré
- **Piège** : ne pas essayer de faire un globe 3D Three.js. Un SVG/Canvas 2D stylisé est plus beau et plus stable.

### Phase 4 — Workflow n8n (0.5 jour)
- [ ] Créer le webhook
- [ ] Ajouter le node HTTP Request vers l'API IA
- [ ] Formater la réponse
- [ ] Tester le aller-retour front ↔ n8n ↔ API
- **Piège** : ne pas sur-complexifier le workflow. 3-4 nodes suffisent.

### Phase 5 — Intégration (0.5 jour)
- [ ] Connecter le front au webhook n8n
- [ ] Implémenter le fallback automatique
- [ ] Tester le scénario complet scène 1→5
- [ ] Tester le mode hors-ligne

### Phase 6 — Polish (1 jour)
- [ ] Ajuster les timings, les animations, les couleurs
- [ ] Ajouter un son d'ambiance si souhaité (optionnel)
- [ ] Capture vidéo de backup
- [ ] Préparer les slides

### Phase 7 — Présentation (0.5 jour)
- [ ] Répéter l'oral
- [ ] Préparer le setup (navigateur plein écran, n8n lancé)
- [ ] Avoir le fallback prêt

---

## 5. MVP

**Ce que le MVP contient :**
- 1 page HTML locale avec planète SVG animée
- 5 scènes dans un JSON
- Navigation manuelle (bouton "scène suivante")
- Compteurs animés (requêtes, MW, foyers)
- Planète qui s'assombrit progressivement
- 1 appel n8n → API IA pour générer le texte de chaque scène
- Fallback local si pas de réseau

**Ce que le MVP NE contient PAS :**
- Pas de globe 3D
- Pas de son
- Pas de mode "tape ton propre prompt"
- Pas d'images générées dynamiquement
- Pas de lecture automatique temporisée

**Pourquoi ça suffit :**
Le MVP montre déjà le concept complet (montée dramatique + blackout), prouve l'intégration technique (n8n + API IA), et livre un impact visuel fort. C'est suffisant pour un jury.

---

## 6. SCÈNES JSON

→ Voir fichier `scenes.json` livré séparément.

---

## 7. PROMPTS IA

### Prompt principal — Texte critique/poétique

```
SYSTEM:
You are a critical narrator for a speculative art installation called DATA-CATCHER. Your voice is poetic, cinematic, and haunting — like a Blade Runner voiceover meets a climate essay. Write in English. Be concise (2-3 sentences max). Never be preachy. Be elegant.

USER:
Scene context: {scene.title}
Current AI requests per second: {scene.requests_per_sec}
Estimated energy consumption: {scene.estimated_mw} MW
Equivalent homes without power: {scene.equivalent_homes}
Blackout level: {scene.blackout_level}%

Write a short critical/poetic commentary for this moment in the installation.
```

### Prompt simplifié (si modèle moins puissant)
```
Write 2 poetic sentences about AI consuming {estimated_mw} MW of energy, leaving {equivalent_homes} homes in the dark. Tone: haunting, cinematic, elegant. No moralizing.
```

### Prompts images (pour pré-génération Midjourney/DALL-E)

**Scène 1 — Calme :**
```
A luminous planet Earth seen from space at night, all city lights glowing warmly, dark cosmos background, cinematic lighting, 8k, photorealistic, serene atmosphere, slight lens flare --ar 16:9 --style raw
```

**Scène 2 — Usage courant :**
```
Planet Earth from space at night, some regions slightly dimmer, faint digital data streams visible in atmosphere, subtle amber warning tones, cinematic, moody, 8k --ar 16:9 --style raw
```

**Scène 3 — Surcharge :**
```
Planet Earth from space, half the city lights extinguished, visible energy drain effect, dark red and amber tones, dystopian atmosphere, dramatic cinematic lighting, 8k --ar 16:9 --style raw
```

**Scène 4 — Blackout :**
```
Planet Earth from space almost entirely dark, only faint scattered lights remaining, deep black cosmos, haunting silence feeling, ultra cinematic, cold blue undertones, 8k --ar 16:9 --style raw
```

**Scène 5 — Réparation :**
```
Planet Earth from space, lights slowly reigniting in scattered points, dawn light on horizon, hopeful but fragile atmosphere, warm golden and cool blue contrast, cinematic, 8k --ar 16:9 --style raw
```

### Prompt ambiance sonore (optionnel, pour Suno/Udio)
```
Dark ambient electronic soundtrack, slow evolving drones, subtle glitch textures, cinematic tension, no drums, no melody, Blade Runner atmosphere, 2 minutes
```

---

## 8. WORKFLOW N8N

### Logique

```
[Webhook] → [Set variables] → [HTTP Request: Claude API] → [Format Response] → [Respond to Webhook]
```

### Détail des nodes

| # | Node | Type | Rôle |
|---|------|------|------|
| 1 | Webhook | Webhook | Reçoit POST du front avec `{ sceneId, narrative_prompt, requests_per_sec, estimated_mw, equivalent_homes, blackout_level }` |
| 2 | Set Variables | Set | Prépare le prompt complet pour l'API |
| 3 | Call Claude API | HTTP Request | POST vers `https://api.anthropic.com/v1/messages` |
| 4 | Extract Text | Set | Extrait `content[0].text` de la réponse |
| 5 | Respond | Respond to Webhook | Renvoie `{ "generated_text": "..." }` au front |

### Variables importantes
- `ANTHROPIC_API_KEY` : dans les credentials n8n
- `model` : `claude-sonnet-4-20250514`
- `max_tokens` : 150

### Format de réponse webhook
```json
{
  "generated_text": "The servers breathe. Ten thousand prompts per second — a quiet hunger that hums beneath the surface of every city."
}
```

### Version minimale : 3 nodes
Webhook → HTTP Request (Claude) → Respond to Webhook

### Version poussée : ajouter
- Un node IF pour vérifier si l'API a répondu correctement
- Un node fallback qui renvoie un texte par défaut si erreur

→ Voir fichier `n8n-workflow.json` livré séparément.

---

## 9. FRONT-END

→ Voir fichier `index.html` livré séparément. (Code complet HTML/CSS/JS en un seul fichier.)

---

## 10. VERSION DE SECOURS

**Préparation :**
1. Lancer chaque prompt manuellement dans Claude ou ChatGPT
2. Copier les 5 textes générés dans `fallback.json`
3. Générer les 5 images de fond et les mettre dans `assets/`
4. Le front détecte automatiquement si n8n ne répond pas (timeout 5s) et bascule sur le fallback

**Structure fallback.json :**
```json
{
  "scene_1": "The grid hums. Seven billion souls draw breath beneath a web of light...",
  "scene_2": "Ten thousand questions every second. The machine answers — and the meter ticks...",
  "scene_3": "The hunger grows. Entire grids stagger under a weight no one can see...",
  "scene_4": "Silence. The last server farm drinks the last megawatt. Somewhere, a city goes dark.",
  "scene_5": "A single light returns. Not from a datacenter — from a window, a candle, a choice."
}
```

**Pour le jour J :**
- Ouvre le fichier HTML en local dans Chrome
- Si n8n tourne → live
- Si n8n ne tourne pas → fallback automatique, aucune différence visuelle

---

## 11. SCRIPTS ORAUX

### Version 30 secondes
« Data-Catcher rend visible le coût invisible de l'IA. C'est une expérience spéculative : une planète dont les lumières s'éteignent au rythme des requêtes IA. Le texte qui accompagne chaque scène est lui-même généré par une IA — elle raconte sa propre empreinte. Techniquement : front local, workflow n8n, API Claude. Artistiquement : dystopie élégante, cinéma, émotion. »

### Version 1 min 30
« Chaque jour, des milliards de prompts sont envoyés à des modèles d'IA. Chaque prompt consomme de l'énergie. Et cette énergie, on ne la voit jamais.

Data-Catcher, c'est un dispositif critique qui rend cette consommation tangible. Le projet prend un flux estimé de requêtes IA — basé sur des hypothèses publiques et transparentes — et le traduit visuellement : une planète dont les lumières s'éteignent progressivement, scène après scène.

Cinq scènes racontent une montée : du calme au blackout, puis une ouverture. Le texte critique qui accompagne chaque scène est généré en temps réel par une IA via un workflow n8n. Ce qui crée une boucle intéressante : l'IA commente sa propre empreinte.

Côté technique, c'est simple et robuste : un front HTML local, n8n qui orchestre, l'API Claude qui génère. Si le réseau tombe, un fallback local prend le relais — le projet reste démontrable.

Côté artistique, je voulais quelque chose de cinématographique. Pas un dashboard, pas un graphique. Une expérience. Sombre, élégante, contemplative. L'idée c'est pas de culpabiliser, c'est de rendre visible. Et peut-être de poser la question : est-ce que le prochain prompt en vaut le coût ? »

### Version 3 minutes
Reprendre la version 1'30 et ajouter :

« Pour les données, je me suis basé sur des publications comme celles de Strubell et al. sur le coût carbone de l'entraînement de modèles, et des rapports de l'IEA sur la consommation des datacenters. Une requête IA consomme en moyenne 10 fois plus qu'une recherche Google classique. À l'échelle mondiale, avec des centaines de milliers de requêtes par seconde, ça représente des centaines de mégawatts en continu.

Les formules que j'utilise sont simples et assumées. Je convertis un nombre de requêtes en mégawatts, puis en équivalent foyers. C'est une traduction, pas une mesure. Le projet ne prétend pas être un instrument scientifique — c'est un objet de design critique.

Si je devais le résumer en une phrase : Data-Catcher, c'est l'IA qui regarde dans un miroir et voit ce qu'elle coûte. »

---

## 12. PLAN DE SLIDES

| Slide | Titre | Contenu texte | Visuel | Oral |
|-------|-------|---------------|--------|------|
| 1 | DATA-CATCHER | Sous-titre : "Chaque prompt a un prix. La Terre le paie." | Planète sombre, typo blanche | Titre + accroche |
| 2 | Problématique | "Comment rendre tangible le coût invisible de l'IA ?" | Fond noir, texte seul | Contextualiser le sujet |
| 3 | Concept | Description en 3 bullets visuels | Schéma simple du dispositif | Expliquer le principe |
| 4 | Démo live | — | Basculer sur le navigateur, montrer le projet | Dérouler les 5 scènes |
| 5 | Architecture | Schéma technique | Diagramme front/n8n/API | Expliquer rapidement la stack |
| 6 | Hypothèses | Note méthodologique | Formules, sources | Assumer les hypothèses |
| 7 | Direction artistique | Moodboard | Captures + références ciné | Parler du parti pris visuel |
| 8 | Ouverture | "Et si chaque prompt affichait son coût ?" | Planète qui se rallume | Conclure |

---

## 13. PRIORITÉS FINALES

### INDISPENSABLE (faire en premier)
- Installer n8n
- Créer le `scenes.json` avec les 5 scènes
- Créer le front HTML avec la planète SVG et les compteurs
- Connecter le front à n8n → API Claude
- Préparer le fallback local
- Préparer le script oral

### RECOMMANDÉ
- Générer les 5 images de fond
- Ajouter des transitions CSS soignées
- Peaufiner la typo et les couleurs
- Capturer une vidéo de démo en backup

### BONUS
- Mode "tape ton propre prompt"
- Ambiance sonore
- Lecture automatique temporisée
- Animation de particules sur la planète

### À ÉVITER
- Globe 3D Three.js (trop fragile, trop long)
- Scraper des données live de trafic IA (impossible proprement)
- Utiliser 15 APIs différentes
- Passer 3 jours sur les images
- Ajouter un backend Node/Express (n8n suffit)

---

## FORMULES DE CALCUL

**Hypothèse de base :**
- 1 requête IA ≈ 0.01 kWh (source : estimations IEA / Patterson et al.)
- 1 recherche Google ≈ 0.0003 kWh → une requête IA ≈ 30x plus

**Formules :**

```
énergie_kWh = nombre_requêtes × 0.01
énergie_MW = énergie_kWh / 1000 × (1 / heures)  → pour un flux par seconde : MW = req_per_sec × 0.01 × 3.6
foyers_équivalents = énergie_MW × 1000 / 1.2  → (1 foyer moyen ≈ 1.2 kW)
blackout_percent = min(100, foyers_équivalents / 50000 × 100)  → plafonné à 100%
```

**Version vulgarisée :**
« Une requête IA, c'est comme allumer une ampoule pendant 6 minutes. À 100 000 requêtes par seconde, c'est l'équivalent de couper le courant à 300 000 foyers. »

> HYPOTHÈSE : ces chiffres sont des ordres de grandeur volontairement dramatisés pour l'effet narratif. Le projet l'assume explicitement.

---

## DIRECTION ARTISTIQUE

**Couleurs :**
- Fond : `#0a0a0f` (noir profond bleuté)
- Texte : `#e8e4dd` (blanc chaud cassé)
- Accent 1 : `#ff6b35` (ambre/orange — énergie, alerte)
- Accent 2 : `#00d4ff` (cyan froid — tech, données)
- Danger : `#ff1744` (rouge vif — surcharge)

**Typo :**
- Titres : `Space Mono` ou `JetBrains Mono` (monospace tech)
- Corps : `Instrument Serif` (élégant, éditorial)
- Compteurs : `Geist Mono` ou `IBM Plex Mono`

**Composition :**
- Planète centrée, grande, dominant l'écran
- Compteurs en bas, discrets mais lisibles
- Texte généré en overlay semi-transparent
- Beaucoup de noir, peu d'éléments

**Effets :**
- Glow sur la planète (box-shadow + filter)
- Compteurs qui défilent avec easing
- Transitions lentes (1.5-2s) entre scènes
- Légère pulsation sur la planète au repos

**Références :**
- *Blade Runner 2049* — lumière, brume, solitude
- *Interstellar* — planète, gravité, temps
- *Adam Curtis* documentaires — narration critique sur images
