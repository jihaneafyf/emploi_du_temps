# Application de Gestion des Emplois du Temps
## Pôle Digital et Intelligence Artificielle — CMC Rabat-Salé-Kénitra

---

## Étapes d'installation

### Prérequis
- PHP >= 8.2
- Composer
- MySQL 8+
- Node.js >= 18
- npm ou yarn

### 1. Cloner / extraire le projet

```bash
# Si vous avez le zip, extrayez-le puis entrez dans le dossier
cd emploi-du-temps
```

### 2. Installer les dépendances PHP

```bash
composer install
```

### 3. Installer les dépendances JS

```bash
npm install
```

### 4. Configurer l'environnement

```bash
cp .env.example .env
php artisan key:generate
```

Modifiez `.env` pour vos paramètres de base de données :

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=emploi_du_temps
DB_USERNAME=root
DB_PASSWORD=votre_mot_de_passe
```

### 5. Créer la base de données

```sql
CREATE DATABASE emploi_du_temps CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 6. Exécuter les migrations et seeders

```bash
php artisan migrate
php artisan db:seed
```

### 7. Compiler les assets

```bash
npm run build
# ou en développement :
npm run dev
```

### 8. Lancer le serveur

```bash
php artisan serve
```

L'application sera disponible sur : http://localhost:8000

---

## Comptes de test

| Rôle        | Email                        | Mot de passe |
|-------------|------------------------------|--------------|
| Admin       | admin@dia.ma                 | password     |
| Formateur   | imane.fritet@dia.ma          | password     |
| Formateur   | mouna.guelsa@dia.ma          | password     |
| Stagiaire   | stagiaire@dia.ma             | password     |

---

## Structure du projet

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Admin/         # Contrôleurs admin
│   │   ├── FormateurController.php
│   │   └── StagiaireController.php
│   ├── Middleware/
│   │   └── RoleMiddleware.php
│   └── Requests/          # Form Request validations
├── Models/
│   ├── User.php
│   ├── Filiere.php
│   ├── Groupe.php
│   ├── Formateur.php
│   ├── Salle.php
│   └── Seance.php
database/
├── migrations/
├── seeders/
│   ├── DatabaseSeeder.php
│   ├── FiliereSeeder.php
│   ├── SalleSeeder.php
│   ├── FormateurSeeder.php
│   └── GroupeSeeder.php
resources/views/
├── layouts/
├── auth/
├── admin/
├── formateur/
└── stagiaire/
```

---

## Fonctionnalités

### Admin
- Dashboard avec statistiques
- CRUD Groupes, Formateurs, Salles, Filières
- Planification des séances (avec contrôle des conflits)
- Consultation planning par groupe / formateur / salle
- Export des emplois du temps

### Formateur
- Consultation de son emploi du temps personnel
- Recherche et filtrage par filière/groupe
- Édition du profil

### Stagiaire
- Consultation de l'emploi du temps de son groupe
- Accès public avec sélecteur filière/groupe

---

## Règles métier

- **Créneaux fixes** : 08h30-11h00, 11h00-13h30, 13h30-16h00, 16h00-18h30
- **6 jours/semaine** : Lundi à Samedi
- **Anti-conflit** : Un groupe / formateur / salle ne peut pas avoir 2 séances sur le même créneau
- **Maximum** : 4 séances par jour par groupe
