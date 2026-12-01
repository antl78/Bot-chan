# Bot-chan

Bot Discord en Python qui archive l'historique des messages d'un serveur dans une base SQLite, pour l'analyser ensuite (requêtes SQL, Power BI, scripts Python).

## Fonctionnalités

- **Collecte de l'historique** : parcourt, sur une période donnée, tous les salons textuels, leurs fils actifs et archivés publics, et les chats des salons vocaux.
- **Stockage SQLite** : chaque message est enregistré avec son auteur, sa date (heure de Paris), son contenu, son salon, ses réactions et, le cas échéant, l'ID du message auquel il répond.
- **Relances sans doublon** : l'ID Discord sert de clé primaire (`INSERT OR IGNORE`), donc relancer un comptage sur une période déjà traitée ne duplique rien.
- **Résistance aux coupures** : en cas d'erreur temporaire (5xx Discord, coupure réseau, timeout), la collecte reprend après le dernier message traité, avec une attente exponentielle (2 s, 4 s, 8 s… plafonnée à 120 s, 8 tentatives au maximum).
- **Statistiques quotidiennes** : après chaque comptage, la table `daily_stats` est recalculée (nombre de messages par jour), dans un thread séparé pour ne pas bloquer le bot.
- **Dédicaces** : une commande publique qui envoie au hasard une image de dédicace marquante de la communauté.
- **Accès restreint** : seuls les utilisateurs dont l'ID figure dans une liste blanche peuvent lancer un comptage, et un seul comptage peut tourner à la fois.

## Commandes

Préfixe : `/botchan `

| Commande | Description | Accès |
|---|---|---|
| `/botchan count <début> <fin>` | Collecte les messages entre deux dates incluses, au format `YYYY-MM-DD`. Exemple : `/botchan count 2026-03-01 2026-03-31` | Liste blanche |
| `/botchan dedicace` | Envoie une image de dédicace tirée au hasard | Tout le monde |
| `/botchan help` | Affiche l'aide | Tout le monde |

## Structure de la base

**Table `messages`**

| Colonne | Type | Description |
|---|---|---|
| `id` | INTEGER (PK) | ID Discord du message |
| `author` | TEXT | Nom d'utilisateur de l'auteur |
| `date` | TEXT | Date et heure (Europe/Paris), `YYYY-MM-DD HH:MM:SS` |
| `content` | TEXT | Contenu du message |
| `channel` | TEXT | Nom du salon ou du fil |
| `reactions` | TEXT | Liste des réactions, ex. `[{'emoji': '👍', 'count': 3}]` |
| `reply_to_message_id` | INTEGER | ID du message auquel celui-ci répond (renseigné seulement pour les messages collectés depuis l'ajout de la colonne) |

**Table `daily_stats`** : `date` (PK), `message_count`.

## Scripts d'analyse

Ces scripts tournent hors du bot, à partir de la base ou d'un export CSV (séparateur `;`, UTF-8) :

- **`word_counts.py`** : pré-calcule les mots les plus utilisés par membre (`author;word;count`) à partir de l'export complet des messages. Il lit le CSV ligne par ligne et filtre les stopwords français, les bots et les mots courts. Avec plusieurs millions de messages, ce pré-calcul en Python est bien plus léger qu'un découpage en DAX ou en Power Query dans Power BI.
- **`top_reactions_alerte.py`** : sort le top des membres et des messages ayant reçu le plus de réactions « alerte » ou « atome » (et leurs variantes) sur un mois, bots exclus.
- **`check_private_threads.py`** : diagnostic en lecture seule qui liste les fils privés archivés et indique combien de leurs messages manquent dans la base (le comptage ne parcourt que les fils archivés publics).

## Installation

Prérequis : Python 3.10 ou plus récent, et une application Discord avec un bot.

```bash
git clone https://github.com/antl78/Bot-chan.git
cd Bot-chan
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

### Configuration du bot Discord

Dans le [portail développeur Discord](https://discord.com/developers/applications), onglet **Bot** :

1. Activez les trois **Privileged Gateway Intents** (Presence, Server Members, Message Content) : le bot utilise `Intents.all()`.
2. Invitez le bot sur votre serveur avec au moins les permissions « Voir les salons » et « Voir l'historique des messages ».

### Variables d'environnement

Copiez `.env.example` en `.env` et complétez-le :

```env
DISCORD_TOKEN=ton_token_ici
DB_PATH=messages.db
ALLOWED_USERS=123456789012345678,987654321098765432
DEDIS_PATH=dedis
```

| Variable | Obligatoire | Description |
|---|---|---|
| `DISCORD_TOKEN` | Oui | Token du bot |
| `ALLOWED_USERS` | Oui, pour `count` | IDs Discord autorisés à lancer un comptage, séparés par des virgules. Vide = personne |
| `DB_PATH` | Non | Chemin du fichier SQLite (par défaut `messages.db`) |
| `DEDIS_PATH` | Non | Dossier des images de dédicaces, en JPG, PNG, GIF ou WEBP (par défaut `dedis/`) |

### Lancement

```bash
python bot-chan.py
```

Un `Dockerfile` et un `Procfile` sont fournis pour un déploiement sur un hébergeur (VPS, Railway…). Pour la collecte, notez que la base dépasse vite le gigaoctet sur un serveur actif : prévoyez le stockage en conséquence.

## Exploitation des données

Le flux mensuel habituel :

1. `/botchan count 2026-11-01 2026-11-30` pour collecter le mois écoulé.
2. Export du mois (ou de toute la table) en CSV depuis SQLite.
3. Chargement dans Power BI (mode Import) pour les tableaux de bord : messages par membre, par heure, par salon, mots les plus utilisés…

## Stack

Python · discord.py · SQLite · pytz · python-dotenv · Power BI
