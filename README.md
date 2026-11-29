# Voice Bot

Application web full-stack de gestion vocale destinée aux espaces éducatifs. Le projet associe une interface React à une API Django avec une base SQLite.

## Fonctionnalités

- Interface utilisateur responsive développée avec React.
- Pages d’accueil, d’inscription et formulaires dédiées.
- Backend Django organisé en applications métier.
- Gestion des données d’administration et des enseignants.
- Communication frontend/backend via Axios.

## Technologies

| Partie | Technologies |
|---|---|
| Frontend | React 17, JavaScript, CSS, React Router, Axios |
| Backend | Python, Django |
| Base de données | SQLite |
| Outils | npm, CRA (`react-scripts`) |

## Structure du projet

```text
voice_bot/
├── backend/
│   └── voiceBot/
│       ├── administration/   # Modèles et logique administrative
│       ├── enseignant/       # Modèles et logique des enseignants
│       ├── voiceBot/         # Configuration Django
│       ├── manage.py
│       └── voiceBot.db.sqlite3
└── frontend/
    ├── public/
    ├── src/
    │   ├── assets/
    │   ├── components/
    │   │   ├── Form/
    │   │   ├── Home/
    │   │   └── Sigup/
    │   ├── App.js
    │   └── Route.js
    └── package.json
```

## Prérequis

- Python 3.8 ou supérieur
- pip
- Node.js 14 ou supérieur
- npm

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/mende237/voice_bot.git
cd voice_bot
```

### 2. Configurer le backend

```bash
cd backend/voiceBot
python -m venv .venv
```

Activer l’environnement virtuel :

```bash
# Linux/macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

Installer Django et préparer la base de données :

```bash
pip install django
python manage.py migrate
```

### 3. Configurer le frontend

Ouvrir un autre terminal :

```bash
cd frontend
npm install
```

## Démarrage

Lancer le serveur Django :

```bash
cd backend/voiceBot
python manage.py runserver
```

Le backend est généralement disponible à l’adresse `http://127.0.0.1:8000/`.

Dans un second terminal, lancer React :

```bash
cd frontend
npm start
```

Le frontend est disponible à l’adresse `http://localhost:3000/`.

## Commandes utiles

### Backend

```bash
python manage.py runserver       # lancer le serveur
python manage.py makemigrations # préparer les modifications du schéma
python manage.py migrate        # appliquer les migrations
python manage.py test           # lancer les tests Django
python manage.py createsuperuser # créer un compte administrateur
```

### Frontend

```bash
npm start # démarrage en mode développement
npm test  # lancer les tests
npm run build # créer une version de production
```

## Tests

Le dépôt contient actuellement des fichiers de test pour les applications Django et les composants React :

```bash
cd backend/voiceBot
python manage.py test

cd ../../frontend
npm test
```

## Sécurité

- Ne commitez jamais de mots de passe, clés API ou secrets réels.
- N’utilisez pas les paramètres de développement pour un déploiement public.
- Avant une mise en production, définissez `SECRET_KEY`, `DEBUG` et les domaines autorisés à partir de variables d’environnement.

## Améliorations possibles

- Finaliser les API REST et la connexion entre React et Django.
- Ajouter une authentification et des rôles utilisateur.
- Centraliser les variables de configuration.
- Ajouter des tests d’intégration et end-to-end.
- Documenter les endpoints et publier une image Docker.

## Auteur

Projet créé par [mende237](https://github.com/mende237).

## Licence

Aucune licence n’est actuellement définie pour ce dépôt. Ajoutez un fichier `LICENSE` si vous souhaitez préciser les conditions de réutilisation.
