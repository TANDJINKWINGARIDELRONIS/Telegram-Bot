# 👻 GHOST BOT — BY MOSTWANTED

### 🤖 Bot intelligent, utile et fun, développé en Python avec l’API Telegram

---

## 🚀 Description du projet

**Ghost Bot** est un bot Telegram multifonction développé avec le framework **python-telegram-bot**.  
Il combine **utilitaires pratiques**, **commandes mathématiques**, **intelligence artificielle (Gemini)**, **météo en temps réel**, **YouTube API**, et des **fonctions amusantes** pour divertir les utilisateurs.

Le bot enregistre automatiquement les utilisateurs, reconnaît l’**administrateur**, et adapte ses réponses selon le statut (Admin 👑 ou Utilisateur 👤).

---

## 🧠 Fonctionnalités principales

### 🎯 Commandes générales
| Commande | Description |
|-----------|--------------|
| `/start` | Enregistre l’utilisateur et affiche un message de bienvenue |
| `/aide` | Affiche la liste des commandes disponibles |
| `/infos` | Donne les informations du bot (version, développeur, contact, etc.) |
| `/test` | Vérifie si le bot est en ligne dans un groupe |

---

### 🔧 SECTION UTILITAIRE
| Commande | Fonction |
|-----------|----------|
| `/hour <ville>` | Donne l’heure locale d’une ville via TimeZoneDB |
| `/getmeteo <ville>` | Donne la météo en temps réel d’une ville 🌦️ |
| `/generate <mots>` | Génère une phrase à partir des mots fournis |
| `/sendto <nom> <message>` | Envoie un message privé à un utilisateur enregistré |
| `/showusers` | Affiche la liste des utilisateurs enregistrés |
| `/question <texte>` | Pose une question à l’IA intégrée (Gemini AI) |

---

### 🧮 SECTION DE TRAVAIL (Mathématiques)
| Commande | Description |
|-----------|-------------|
| `/addition a b` | Calcule la somme de deux nombres |
| `/soustraction a b` | Fait la différence entre deux nombres |
| `/multiplication a b` | Multiplie deux nombres |
| `/division a b` | Divise deux nombres (avec gestion d’erreur sur zéro) |
| `/exp a b` | Calcule la puissance a^b |
| `/modulo a b` | Calcule le reste de la division a mod b |

---

### 🎵 SECTION MULTIMÉDIA
| Commande | Fonction |
|-----------|----------|
| `/audio <nom musique>` | Télécharge et envoie la musique depuis YouTube 🎧 |
| `/movie <nom vidéo>` | Recherche une vidéo ou une playlist sur YouTube 📹 |

---

### 🎲 SECTION FUN
| Commande | Description |
|-----------|-------------|
| `/de` | Lance un dé 🎲 |
| `/coin` | Lance une pièce 🪙 |
| `/predict <ligue>` | Donne des prédictions de matchs (API Football Data) ⚽ |
| `/citation` | Envoie une citation inspirante au hasard 💬 |

---

## 🧰 Technologies utilisées

- **Langage :** Python 3.x  
- **Framework :** python-telegram-bot  
- **APIs intégrées :**
  - 🌦️ OpenWeatherMap
  - 🕒 TimeZoneDB
  - 📺 YouTube Data API v3
  - ⚽ Football Data API
  - 🤖 Google Gemini AI (genai)

---

## 🧩 Structure du projet

```
📦 GHOST_BOT/
├── main.py                 # Script principal du bot
├── users1.json             # Fichier contenant les utilisateurs enregistrés
├── members.json            # Données complémentaires
├── meteo.json              # Historique des données météo
├── requirements.txt        # Librairies nécessaires
└── README.md               # Documentation du bot
```

---

## ⚙️ Installation et exécution

### 1️⃣ Cloner le projet
```bash
git clone https://github.com/TANDJINKWINGARIDELRONIS/Telegram-Bot.git
cd Telegram-Bot
```

### 2️⃣ Installer les dépendances
```bash
pip install -r requirements.txt
```

### 3️⃣ Créer un fichier `.env`
```env
BOT_TOKEN=TON_TOKEN_TELEGRAM
API_KEY=TA_CLE_OPENWEATHER
OPENIA_KEY=TA_CLE_GEMINI
KEY_TIME=TA_CLE_TIMEZONEDB
YOUTUBE_API=TA_CLE_YOUTUBE
FOOTBALL=TA_CLE_FOOTBALL_DATA
```

### 4️⃣ Lancer le bot
```bash
python main.py
```

---

## 👑 Gestion des utilisateurs

Lorsqu’un utilisateur envoie `/start`, il est automatiquement enregistré dans `users1.json` :

```json
{
  "123456789": {
    "first": "John",
    "last": "Doe",
    "full": "John Doe",
    "username": "john_doe"
  }
}
```

L’admin est défini via :  
```python
admin_id = 7799721970
```

---

## 🧠 IA intégrée (Gemini)
Ghost utilise **Gemini 2.5 Pro** pour répondre aux questions :

```
/question Pourquoi le ciel est bleu ?
```

---

## 💡 Idées d’amélioration
- Ajout de mini-jeux (quiz, pendu, devinette)
- Gestion automatique des groupes
- Système de points/XP
- Base de données SQLite
- Gestion des reponses auto par l'IA
---

## 👨‍💻 Auteur

👑 **MOSTWANTED**  
📱 WhatsApp : +237 655 56 26 34  
💻 Facebook Lite : Ridel Tandji  
🤖 Telegram : [@MostwantedX_bot](https://t.me/MostwantedX_bot)
💻 Github : https://github.com/TANDJINKWINGARIDELRONIS
---

## 📜 Licence

Projet sous licence **MIT** — libre d’utilisation et de modification à des fins éducatives.  
Crédit requis : “Développé par MOSTWANTED 👑”.
