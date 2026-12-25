# LINO — CS2 Skin Changer (External · Open Source)

**LINO** est un skinchanger externe pour Counter-Strike 2, écrit en C++20 avec Dear ImGui (DirectX 11).
Il fonctionne **sans injection DLL**, **sans driver** et **sans modifier les fichiers du jeu** : il lit et écrit directement dans la mémoire de `cs2.exe` via les API Windows (`ReadProcessMemory` / `WriteProcessMemory`).

> ⚠️ **Avertissement** : ce projet est fourni à des fins éducatives et de recherche. Utiliser un skinchanger en multijoueur est contraire aux CGU de Valve et peut entraîner un bannissement VAC. Testez uniquement sur un compte secondaire et en mode hors ligne (`-insecure`).

---

## ✨ Fonctionnalités

- 🎨 **Skins d'armes** — applique n'importe quel paint kit sur l'arme tenue en main
- 🔪 **Couteaux** — remplace les couteaux par défaut (42/59) par n'importe quel modèle + finition
- 🧤 **Gants** — remplacement des gants (expérimental)
- 🔍 **Recherche intégrée** — filtre les skins par nom en temps réel
- 🗂️ **Grille de cartes** — interface style ERSERK (sombre, rouge vif, 5 colonnes)
- 🌗 **Thème sombre / clair** — bascule instantanée depuis le bandeau supérieur
- 💾 **Sauvegarde de config** — les choix sont conservés entre les sessions
- 🖥️ **Overlay transparent** — s'affiche par-dessus CS2, sans capturer la souris en dehors du menu
- 🔑 **Raccourcis** — `INSERT` ouvre/ferme le menu, `END` quitte proprement

---

## 🧠 Comment ça marche

LINO est un **processus externe** (`skinchanger.exe`). Il ne s'injecte pas dans CS2.

### 1. Attache au processus
Au lancement, LINO :
- trouve le PID de `cs2.exe` via `CreateToolhelp32Snapshot`
- ouvre un handle avec `OpenProcess(PROCESS_VM_READ | PROCESS_VM_WRITE | PROCESS_VM_OPERATION)`
- récupère la base de `client.dll` via `Module32First/Next`

### 2. Lecture des offsets
Les offsets sont chargés depuis le dossier `output/` généré par **[a2x/cs2-dumper](https://github.com/a2x/cs2-dumper)** :
- `offsets.json` / `offsets.hpp` — offsets globaux (`dwEntityList`, `dwLocalPlayerPawn`, etc.)
- `client_dll.hpp` — offsets de schéma (`m_iItemDefinitionIndex`, `m_pWeaponServices`, etc.)

### 3. Résolution des entités
Pour trouver l'arme tenue en main :
1. Lire `dwLocalPlayerPawn` → pointeur vers le pawn local
2. Lire `m_pWeaponServices` dans le pawn
3. Lire `m_hMyWeapons` (vecteur de handles) dans `CPlayer_WeaponServices`
4. Résoudre chaque handle via `dwEntityList`
5. Lire `m_iItemDefinitionIndex` dans `C_EconItemView` pour identifier l'arme

### 4. Application du skin
Une fois l'arme trouvée :
- `m_iItemIDHigh = 0xFFFFFFFF` (force le mode « fallback »)
- `m_nFallbackPaintKit` = ID du paint kit choisi
- `m_nFallbackSeed` = seed aléatoire
- `m_flFallbackWear` = usure (0.0 = Factory New)
- `m_nFallbackStatTrak` = compteur StatTrak (optionnel)
- écriture des attributs `CEconItemAttribute` (paint kit, seed, wear)

Le jeu reconstruit alors le matériau composite de l'arme avec le nouveau skin — **côté client uniquement**.

### 5. Rendu de l'overlay
L'interface est dessinée avec **Dear ImGui** sur une fenêtre `WS_EX_LAYERED | WS_EX_TOPMOST | WS_EX_TRANSPARENT` :
- fond transparent, seule la fenêtre du menu est opaque
- `WM_NCHITTEST` renvoie `HTTRANSPARENT` quand le curseur n'est pas sur le menu → les clics passent au jeu
- `DwmExtendFrameIntoClientArea` + `SetLayeredWindowAttributes` pour la transparence

---

## 📦 Installation

### Prérequis
- Windows 10 / 11 x64
- Visual Studio 2022 (ou Build Tools) avec la charge de travail **Développement Desktop en C++**
- CS2 installé et lancé

### Compilation
1. Clone le dépôt :
   ```bash
   git clone https://github.com/<ton-pseudo>/LINO.git
   cd LINO
