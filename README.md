
# JOJ News — Journal Officiel des Supporters

JOJ News est une application web d'actualités sportives consacrée aux Jeux Olympiques de la Jeunesse de Dakar 2026. Elle permet de publier et de consulter des articles sportifs ainsi que d'interagir à travers des commentaires.

## Application en ligne

JOJ News est déployé sur alwaysdata et accessible à l'adresse suivante :

**[Accéder à JOJ News](https://joj-news.alwaysdata.net/)**

## Stack technique

- Python 3.14
- Django 6.0.11
- HTML5 / CSS3
- Bootstrap 5
- MySQL / MariaDB
- Django Auth
- Django Signals (post_save)
- Class-Based Views (CBV)
- django-cleanup==9.0.0
- mysqlclient==2.2.8
- pillow==13.0.0
- python-dotenv==1.2.2
- asgiref==3.11.1
- sqlparse==0.6.1

---

## Fonctionnalités

### Administration

- Création, modification et suppression des catégories.
- Gestion des articles et de leurs images.
- Gestion des utilisateurs et des commentaires.
- Accès réservé aux utilisateurs disposant des permissions nécessaires.

### Utilisateurs

- Inscription, connexion et déconnexion avec Django Auth.
- Consultation des articles publiés.
- Recherche d'articles par catégorie.
- Pagination des articles.
- Interaction avec les articles via les commentaires.

### Commentaires

- Publication de commentaires depuis un compte utilisateur.
- Modification et suppression de ses propres commentaires.
- Contrôle des permissions avec LoginRequiredMixin et UserPassesTestMixin.
- Affichage des commentaires sous chaque article.

### Notifications

- Déclenchement automatique d'une notification lors de la publication d'un commentaire.
- Utilisation du signal Django post_save.
- Notifications affichées dans la console.
- Envoi réel des emails non configuré.

---

## Sécurité

- Authentification et gestion des permissions avec Django Auth.
- Protection contre les attaques CSRF.
- Séparation des accès utilisateurs et administrateurs.
- Gestion des informations sensibles via les variables d'environnement.
- Désactivation du mode DEBUG en production.
- Sécurisation des cookies de session et CSRF.
- Redirection automatique des requêtes HTTP vers HTTPS.
- Protection HSTS.
- Activation du mode strict de MariaDB.

---

## Interface utilisateur

- Interface responsive conçue avec Bootstrap 5.
- Carrousel des articles récents.
- Affichage des articles sous forme de cartes.
- Mise en page adaptée aux ordinateurs, tablettes et smartphones.
- Interface de recherche et de consultation des actualités.

---

## Déploiement

L'application est hébergée sur alwaysdata avec les technologies suivantes :

- Serveur Linux.
- Python WSGI (uWSGI).
- Base de données MariaDB 11.8.
- Certificat HTTPS.
- Gestion des fichiers statiques et médias.
- Accès distant sécurisé via SSH.

---

## Organisation du projet (Git)

- Projet pédagogique réalisé en binôme.
- Gestion du code source avec Git et GitHub.
- Développement sur des branches distinctes.
- Fusion des modifications après validation.
- Branche main utilisée pour le déploiement.

---

## Installation du projet

### 1. Cloner le dépôt

```bash
git clone https://github.com/Dadowatt/joj_news.git
cd joj_news
```

### 2. Créer un environnement virtuel

```bash
python -m venv .venv
```

Activation sous Windows (PowerShell) :

```powershell
.\.venv\Scripts\Activate.ps1
```

Activation sous Linux ou macOS :

```bash
source .venv/bin/activate
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Configurer la base de données

Créer une base de données MySQL ou MariaDB.

### 5. Configurer les variables d'environnement

Créer un fichier `.env` à la racine du projet en utilisant le fichier `.env.example` comme modèle.

Générer une clé secrète Django :

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Renseigner les variables suivantes :

```dotenv
DJANGO_SECRET_KEY='votre_cle_secrete'
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=joj_news
DB_USER=votre_utilisateur
DB_PASSWORD='votre_mot_de_passe'
DB_HOST=127.0.0.1
DB_PORT=3306
```

Adapter les paramètres aux identifiants de votre base de données locale.

Le fichier `.env` ne doit jamais être envoyé sur GitHub.

### 6. Appliquer les migrations

```bash
python manage.py migrate
```

### 7. Créer un compte administrateur

```bash
python manage.py createsuperuser
```

### 8. Démarrer le serveur de développement

```bash
python manage.py runserver
```

L'application est accessible à l'adresse :

http://127.0.0.1:8000/

L'interface d'administration est accessible à l'adresse :

http://127.0.0.1:8000/admin/

## Auteurs

Projet réalisé en binôme dans le cadre de la formation en développement web de Simplon Sénégal.

- [Dado Watt](https://github.com/Dadowatt)
- [Birane Ly](https://github.com/Birane-LY)