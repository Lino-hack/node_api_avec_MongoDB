# API REST - Liste de tâches (TODO List) avec MongoDB & Authentification

Ce projet est une **API REST** développée avec **Node.js**, **Express** et **MongoDB**.  
Elle permet de gérer une liste de tâches (CRUD complet) avec un système d’authentification JWT.  

---

##  Fonctionnalités principales

-  Authentification avec **JWT**
-  Inscription et connexion utilisateur
-  CRUD complet sur les tâches (création, lecture, mise à jour, suppression)
-  Chaque utilisateur gère **ses propres tâches**
-  Persistance des données avec **MongoDB**

---

##  Technologies utilisées

- **Node.js**
- **Express.js**
- **MongoDB** & **Mongoose**
- **JWT (jsonwebtoken)**
- **bcryptjs** (hachage de mots de passe)
- **dotenv** (variables d’environnement)
- **Nodemon** (pour le développement)

---

##  Installation et exécution

###  Cloner le projet

```bash
git clone https://github.com/Lino-hack/node_api_avec_MongoDB.git
cd node_api_avec_MongoDB
```

###  Installer les dépendances

```bash
npm install
```

###  Configurer l’environnement

Créer un fichier `.env` à la racine du projet avec le contenu suivant :

```env
PORT=3000
MONGO_URI=mongodb://localhost:27017/todo_api
JWT_SECRET=ton_secret_jwt
```

###  Lancer le serveur

```bash
npm start
```

ou en mode développement :

```bash
npm run dev
```

L’API sera accessible sur :  
 **http://localhost:3000**

---

##  Endpoints disponibles

###  Authentification

| Méthode | Endpoint | Description |
|----------|-----------|--------------|
| POST | `/api/auth/register` | Inscription d’un nouvel utilisateur |
| POST | `/api/auth/login` | Connexion et récupération du token JWT |
| GET | `/api/auth/me` | Récupération du profil de l’utilisateur connecté |

---

###  Gestion des tâches

> Toutes les routes suivantes nécessitent un **token JWT valide** dans les headers (`Authorization: Bearer <token>`)

| Méthode | Endpoint | Description |
|----------|-----------|--------------|
| GET | `/api/tasks` | Liste toutes les tâches de l’utilisateur |
| GET | `/api/tasks/:id` | Récupère une tâche spécifique |
| POST | `/api/tasks` | Crée une nouvelle tâche |
| PUT | `/api/tasks/:id` | Met à jour une tâche |
| DELETE | `/api/tasks/:id` | Supprime une tâche |

**Exemple de création de tâche :**

```json
{
  "title": "Faire les courses",
  "description": "Acheter du pain et du lait",
  "priority": "high",
  "dueDate": "2025-11-01"
}
```

---

##  Validation des données

- `title` est **obligatoire**
- `priority` doit être parmi : `low`, `medium`, `high`
- `dueDate` doit être une **date valide**

---

##  Gestion des erreurs

| Code | Description |
|------|--------------|
| 400 | Données invalides |
| 401 | Authentification requise |
| 404 | Ressource non trouvée |
| 500 | Erreur serveur interne |

---

##  Exercice 2.3 – Intégration MongoDB

Les données sont désormais **stockées dans MongoDB** au lieu d’un tableau en mémoire.  
Une base de données `todo_api` a été créée localement.

### Sauvegarde (Dump) de la base de données

La base de données est exportée sous forme de fichiers JSON pour chaque collection :  

- `users.json` → contient tous les utilisateurs  
- `tasks.json` → contient toutes les tâches  

Ces fichiers sont disponibles dans le dossier :  
`dump_todo_api_json/`

Tu peux les réimporter dans MongoDB avec la commande `mongoimport` :

```bash
mongoimport --db todo_api --collection users --file dump_todo_api_json/users.json --jsonArray
mongoimport --db todo_api --collection tasks --file dump_todo_api_json/tasks.json --jsonArray


---

## 🧪 Outils recommandés

- **Postman** → pour tester les routes
- **MongoDB Compass** → pour visualiser les collections
- **GitHub** → pour le partage du code

---

##  Auteur

Projet réalisé par **Alioune Ndiaye**  
 Dans le cadre des exercices **Node.js / Express / MongoDB (CRUD + Auth JWT)**  
 [Lien GitHub du projet](https://github.com/Lino-hack/node_api_avec_MongoDB)
