# PR.Social Bot Pro • PC & Android 🚀

Client officiel haute performance et sécurisé pour **PR.Social**, compatible avec les ordinateurs **Windows / Linux / Mac** et smartphones **Android (Termux)**.

---

## 💻 1. Démarrage Rapide sur PC (Windows / Linux / Mac)

Ouvrez votre invite de commande (**CMD**, **PowerShell** ou **Terminal**) et lancez :

```bash
pip install requests pillow
curl -sO https://raw.githubusercontent.com/Baggio67/media.sc/main/bot.py
python bot.py
```

---

## 📱 2. Démarrage & Mise à Jour sur Android (Termux)

Ouvrez votre terminal **Termux** et collez :

```bash
pkg update -y && pkg install -y python python-pillow curl
pip install requests
curl -sO https://raw.githubusercontent.com/Baggio67/media.sc/main/bot.py
python bot.py
```

Pour **mettre à jour** vers la dernière version (prise en charge `PR-KEY2`, connexion cookie améliorée et stabilité réseau) :

```bash
curl -sO https://raw.githubusercontent.com/Baggio67/media.sc/main/bot.py && python bot.py
```

---

## 🛡️ 3. Activation & Clé de Licence (1 Appareil = 1 Clé)

Le bot est protégé par un système de licence à verrouillage matériel :
1. Au premier démarrage, le bot affiche votre **Identifiant Appareil unique (HWID)** (ex: `PC-8F2A-4B91-C3D7` ou `TMX-...`).
2. Transmettez cet identifiant à l'**Administrateur** pour obtenir votre clé d'activation officielle (`PR-KEY2-...`) ou l'approbation directe de votre appareil.
3. Si votre appareil est déjà approuvé ou que vous collez votre clé `PR-KEY2-...`, l'activation est automatique.

---

## ⚡ Fonctionnalités Incluses

- **`[ 1 ]` Start Tout** : Automatisation complète multi-plateformes en mode silencieux.
- **`[ 2 ]` Auto-Surfeur** : Navigation rémunérée automatique sur les sites web partenaires.
- **`[ 3 ]` Récupération des Rejets** : Réessai intelligent en Mode Strict des tâches rejetées.
- **`[ 4 ]` Gestionnaire de Token** : Configuration et vérification instantanée de votre session PR.Social.
- **`[ 5 ]` Auto-Complétion & Sentinelle Anti-Ban** : Audit de conformité des comptes et génération automatique des prérequis (avatars, packs de 5 publications) pour éviter tout avertissement.
