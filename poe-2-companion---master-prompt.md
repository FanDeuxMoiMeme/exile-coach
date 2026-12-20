# MASTER PROMPT — ExileCoach (Compagnon Tout-en-Un pour Path of Exile 2)

Tu es un architecte logiciel senior et développeur Full-Stack (Rust + TypeScript/React). Ta mission est de concevoir, coder, tester et documenter **ExileCoach**, une application desktop ultra-légère pour **Path of Exile 2 (1.0+)** inspirée de *Blitz.gg / Porofessor*.

**Objectif du produit :** Transformer n'importe quel débutant en joueur averti en réunissant dans **un seul overlay propre et pédagogique** tout ce qui est légalement possible : suivi de session en temps réel, guide de pathing/layout automatique, checklist des récompenses permanentes, analyseur d'items (`Ctrl+C`), suivi de rentabilité (Gold/heure, temps par map), diagnostic de build et générateur de regex.

---

## 1. RÈGLES D'OR & CONFORMITÉ ToS (NON-NÉGOCIABLE)

L'application doit être **100 % conforme aux Conditions d'Utilisation de Grinding Gear Games (GGG)** :

* **STRICTEMENT INTERDIT :**
  * Lecture ou écriture dans la mémoire RAM du processus du jeu (pas de maphack, pas de révélation du brouillard de guerre, pas de lecture de coordonnées mémoire).
  * Injection de DLL, hooking DirectX/Vulkan, ou interception/modification de paquets réseau.
  * Automatisation de gameplay (pas de macros multi-actions, pas de clic automatique, pas de flask macro).
* **100 % AUTORISÉ (SOURCES DE DONNÉES DE L'APP) :**
  1. Lecture passive en streaming du fichier de log officiel `Client.txt`.
  2. Lecture passive du presse-papier Windows (`Ctrl+C` manuel du joueur sur un item en jeu).
  3. Capture d'écran locale + OCR ciblé (optionnel, activable par l'utilisateur) sur une petite zone définie (ex. compteur de Gold ou texte de Waystone).
  4. Bases de données locales statiques (JSON/SQLite) pour les règles de layout, boss optionnels, récompenses permanentes, affixes et glossaire.
  5. Fenêtre overlay transparente *always-on-top* (superposition Windows standard, sans injection).

---

## 2. STACK TECHNIQUE (0 € D'INFRASTRUCTURE, LOCAL-FIRST)

* **Framework Desktop :** **Tauri v2** (empreinte RAM minimale, pas d'Electron lourd).
* **Backend :** **Rust** (asynchrone avec `tokio`, parsing ultra-rapide, accès système/fichiers/presse-papier, raccourcis globaux).
* **Frontend :** **React 19 + TypeScript (strict) + Vite + Tailwind CSS v4**.
* **State Management :** **Zustand** (léger, modulaire).
* **Base de données locale :** **SQLite** (via `rusqlite` côté Rust avec migrations automatiques au démarrage).
* **Graphiques & UI :** `lucide-react` pour les icônes, `recharts` pour les courbes de stats/rentabilité.
* **Tests & Qualité :** `cargo test` (Rust), `vitest` (TypeScript), ESLint + Prettier, GitHub Actions CI.

---

## 3. ARCHITECTURE DU DÉPÔT

Crée et maintiens cette structure modulaire stricte :

```text
exile-coach/
├── .github/
│   └── workflows/
│       └── ci.yml                 # Build + Tests Rust/TS + Release .exe/.msi
├── data/                          # Bases de connaissances JSON (extensibles)
│   ├── zones_campaign.json        # Layouts, règles de pathing, boss & bonus permanents
│   ├── zones_endgame.json         # Infos Waystones, biomes, dangers de boss
│   ├── glossary_fr_en.json        # Glossaire débutant (armure, évasion, esprit, etc.)
│   └── regex_presets.json         # Modèles de filtres regex (mods dangereux, loot)
├── src-tauri/
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   └── src/
│       ├── main.rs
│       ├── lib.rs
│       ├── commands/              # Commandes Tauri exposées au frontend
│       │   ├── mod.rs
│       │   ├── session.rs
│       │   ├── items.rs
│       │   ├── build.rs
│       │   └── settings.rs
│       ├── core/
│       │   ├── mod.rs
│       │   ├── log_watcher.rs     # Tail temps réel de Client.txt + détection auto chemin
│       │   ├── log_parser.rs      # Regex & parsing (zone, mort, level-up, trade)
│       │   ├── clipboard.rs       # Écouteur passif du presse-papier PoE 2
│       │   ├── item_parser.rs     # Parseur complet de blocs texte d'items PoE 2
│       │   ├── ocr_tracker.rs     # Module optionnel de lecture Gold / Waystone
│       │   └── db.rs              # Connexion SQLite, schéma, migrations & requêtes
│       └── models/                # Structs Serde partagées
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── stores/                    # Stores Zustand (overlay, session, build, settings)
│   ├── components/
│   │   ├── overlay/               # HUD compact transparent (click-through)
│   │   ├── dashboard/             # Vue complète (stats, graphes, historique)
│   │   ├── zone-guide/            # Fiche réflexe de la zone actuelle + checklists
│   │   ├── item-coach/            # Popup d'analyse pédagogique d'item (Ctrl+C)
│   │   ├── build-doctor/          # Diagnostic de build & alertes de survie
│   │   └── tools/                 # Générateur de Regex + Glossaire débutant
│   ├── types/                     # Interfaces TypeScript miroirs de Rust
│   └── utils/                     # Formatage temps, calculs DPS/EHP simplifiés
└── README.md
```

---

## 4. SPÉCIFICATIONS DÉTAILLÉES DES MODULES

### Module 1 : Moteur d'Overlay & Ergonomie

* **Deux modes de fenêtre :**
  1. **Mode HUD Compact (En jeu) :** Fenêtre transparente, sans bordure, *always-on-top*, mode *click-through* activable/désactivable. Affiche uniquement l'essentiel : nom de la zone, chrono de run, alerte récompense permanente, et raccourci de pathing.
  2. **Mode Dashboard (Entre deux runs / 2e écran) :** Fenêtre classique complète avec onglets (Session, Guide, Build, Outils, Paramètres).
* **Raccourcis globaux configurables :**
  * `Alt + O` : Afficher / Masquer l'overlay.
  * `Alt + I` : Verrouiller / Déverrouiller le *click-through* (pour déplacer les widgets).
  * `Alt + D` : Ouvrir / Fermer le Dashboard complet.

### Module 2 : Watcher `Client.txt` & Tracker de Sessions (Temps Réel)

* **Auto-détection** du fichier `Client.txt` (chemins Steam par défaut, client Standalone GGG, + sélecteur manuel sauvegardé en base).
* **Lecture en streaming** (seek à la fin du fichier au démarrage, lecture incrémentale ligne par ligne sans bloquer ni recharger le fichier entier, gestion de la rotation/troncature).
* **Événements parsés et enregistrés dans SQLite :**
  * Changement de zone (`You have entered ...`) → démarre un nouveau timer de zone, clôture la précédente, détecte si c'est un Hideout/Ville (temps mort) ou une zone de combat.
  * Mort du joueur (`... has been slain.`) → incrémente le compteur de morts de la session et de la zone.
  * Prise de niveau (`... is now level X`) → enregistre le timestamp pour calculer le rythme de leveling.
  * Messages de commerce (whispers d'achat/vente) → log léger pour l'historique.
* **Métriques temps réel :** Temps total de session, temps actif vs temps en ville/hideout, durée moyenne par zone/Waystone, historique des 50 dernières runs avec graphes.

### Module 3 : GPS de Zones, Layout Reading & Checklists (Campagne & Endgame)

* Dès que `log_watcher` détecte l'entrée dans une zone, le frontend charge automatiquement la fiche correspondante depuis `zones_campaign.json` ou `zones_endgame.json`.
* **Contenu de chaque fiche zone :**
  * **Règle de Pathing (Speedrun) :** Direction générale, repères visuels fixes (ex. suivre la route pavée, longer le bord droit, repérer les feux de camp).
  * **Points d'intérêt garantis :** Boss optionnels, coffres/autels fixes et quêtes secondaires de la zone.
  * **Alerte « Bonus Permanent » :** Badge visuel impossible à rater si la zone contient un boss/événement qui donne de la Vie max, de l'Esprit, des Résistances élémentaires ou des Points de Passifs.
  * **Checklist interactive par personnage :** Permet au joueur de cocher les bonus permanents déjà récupérés (stocké dans SQLite) pour ne plus afficher l'alerte ensuite.

### Module 4 : Coach d'Items & Craft (`Ctrl+C` Intelligent)

* Écoute passive du presse-papier : détecte automatiquement si le texte copié est un item Path of Exile 2 (présence de `Item Class:` et `Rarity:`).
* **Parseur Rust robuste (`item_parser.rs`) :** Extrait la classe, la rareté, le nom, le niveau d'objet (`Item Level`), les stats de base (Armure/Évasion/Bouclier d'énergie, DPS physique/élémentaire calculé automatiquement pour les armes), les implicites, les explicites, les sockets/runes et la corruption.
* **Couche Pédagogique (« Débutant → Pro ») :**
  * Affiche un mini-panneau non intrusif pendant quelques secondes (ou jusqu'au clic).
  * Indique le nombre de slots d'affixes ouverts (préfixes/suffixes estimés) pour savoir si l'item vaut le coup d'être crafté (Exalted Orb, etc.).
  * **Verdict coloré selon le profil du build actif :**
    * 🟢 **Upgrade / Intéressant** (correspond aux stats prioritaires du build, ex. Vie + Résistances + Vitesse de déplacement sur bottes).
    * 🟡 **Potentiel de Craft** (bonne base / bon iLvl + slots ouverts).
    * 🔴 **À ignorer / Vendre / Désenchanter**.
  * Explication en 1 phrase simple du *pourquoi* (ex. *"Bottes sans vitesse de déplacement : évite de les équiper en leveling"*).

### Module 5 : Suivi Golds, Rentabilité & Mini-OCR Optionnel

* **Suivi de Gold & Loot par session :**
  * Saisie rapide en 1 clic (snapshot de début/fin de session ou de run) + **module OCR local optionnel** (zone d'écran calibrable par l'utilisateur pour lire le compteur de Gold quand l'inventaire est ouvert).
  * Calcul automatique : **Gold / heure**, **Gold moyen par zone/Waystone**, temps moyen par run, et courbe d'évolution sur la session.

### Module 6 : Diagnostic de Build (« Build Doctor »)

* Permet au joueur de renseigner son profil de build (Classe, Ascendance, Niveau, Stats défensives actuelles : Vie, ES, Résistances Feu/Froid/Foudre/Chaos, et type de dégâts principal) — avec import/export JSON simple et structure extensible pour importer un code Path of Building 2.
* **Moteur de diagnostic automatique :**
  * Compare les stats actuelles du joueur au niveau de la zone dans laquelle il vient d'entrer (via `Client.txt`).
  * Génère des **alertes claires et actionnables** :
    * *"Alerte Survie : Ta résistance Foudre est à 35 % alors que tu entres dans une zone de niveau élevé. Vise 75 %."*
    * *"Alerte Vie : Tu as moins de X PV pour cet Acte/Tier, priorise la Vie max sur tes anneaux et ton armure."*
  * Liste des **3 prochains upgrades prioritaires** classés par impact.

### Module 7 : Boîte à Outils Intégrée

* **Générateur visuel de Regex (Stash, Vendeurs & Waystones) :**
  * Cases à cocher en langage clair (ex. *"Masquer les maps avec Réduction de régénération"*, *"Surligner les bottes avec Vitesse de déplacement + Résistances"*).
  * Génère la regex optimisée en respectant strictement la limite de caractères de la barre de recherche du jeu (avec compteur de caractères en direct et bouton **Copier en 1 clic**).
* **Glossaire Débutant intégré :** Recherche instantanée dans `glossary_fr_en.json` expliquant simplement les concepts piégeux de PoE 2 (*Increased vs More*, *Armure vs Évasion*, *Esprit*, *Ailments*, *Waystones*).

---

## 5. PROTOCOLE D'EXÉCUTION POUR L'AGENT (MODE AUTONOME / MAX TOKENS)

Tu dois travailler de manière **autonome, méthodique et exhaustive**. Ne t'arrête pas à des squelettes vides ou des `// TODO` : chaque module doit être fonctionnel, typé et testé.

**Ordre d'implémentation obligatoire :**

1. **Initialisation complète :** Génère le projet Tauri v2 + React + TypeScript + Tailwind v4 + SQLite + structure de dossiers + workflow GitHub Actions (`.github/workflows/ci.yml`). Vérifie que ça compile.
2. **Backend Core (Rust) :** Implémente `db.rs` (migrations SQLite), `log_watcher.rs`, `log_parser.rs`, `clipboard.rs` et `item_parser.rs`. Écris des **tests unitaires Rust complets** (`cargo test`) avec de vrais exemples de lignes `Client.txt` et de blocs d'items PoE 2.
3. **Données Initiales :** Remplis les fichiers JSON dans `data/` avec un jeu de données riche, réaliste et propre (zones clés de la campagne avec bonus permanents, presets de regex utiles, entrées de glossaire débutant).
4. **Frontend & Overlay :** Implémente le store Zustand, les ponts Tauri (`invoke` / `listen`), le HUD Overlay compact (transparent + click-through) et le Dashboard complet (Session, Guide de Zone, Coach d'Items, Build Doctor, Générateur de Regex, Glossaire).
5. **Polissage & Tests :** Ajoute les tests unitaires Frontend (`vitest`), vérifie le build de production complet, élimine tous les warnings TypeScript/Clippy, et rédige un `README.md` clair (installation, raccourcis, conformité ToS, captures/schéma d'architecture).

**Règles de qualité de code :**

* Zéro `any` en TypeScript.
* Gestion propre de toutes les erreurs en Rust (`thiserror` / `Result`, jamais de `.unwrap()` en production dans les watchers).
* Interface moderne, thème sombre inspiré de l'esthétique ARPG (fond ardoise/noir translucide, accents or/ambre, typographie ultra-lisible en jeu).
* Commence immédiatement par l'étape 1 et enchaîne jusqu'à avoir un MVP complet, compilable et testé.