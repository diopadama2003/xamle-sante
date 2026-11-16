# Xamlé Santé

**Annuaire intelligent des spécialistes et des urgences médicales de Ziguinchor** (Projet 13, L3 Ingénierie Informatique, UASZ).

*Xamlé* signifie « connaître » en wolof : l'application aide les patients et leurs familles à trouver le bon professionnel, l'urgence la plus proche, et à suivre la situation sanitaire de leur quartier.

| |  |
|---|--|
| Site en ligne | ![img.png](img.png) |
| API (Swagger) | https://xamle-sante-api.onrender.com/swagger-ui.html |
| Auteur | Adama diop et Isseu fall, L3 Ingénierie Informatique, UASZ |

> L'API est hébergée sur l'offre gratuite de Render : après 15 minutes sans visite, elle s'endort et la première requête peut prendre environ une minute. Ouvre `https://xamle-sante-api.onrender.com/api/health` pour la réveiller.

---

## Fonctionnalités

**Patient / citoyen**
- Annuaire des spécialistes : recherche par spécialité, langue, quartier, disponibilité et distance, résultats sur une carte Leaflet triés par distance.
- Annuaire des établissements (hôpitaux, cliniques, pharmacies, dispensaires, centres de santé) avec horaires, services et carte.
- **Module SOS** : localisation GPS, liste des urgences les plus proches, SMS de position envoyé à un proche, numéros d'urgence (SAMU 1515, pompiers 18, police 17).
- Prise de rendez-vous vidéo avec **règlement symbolique de 1 000 FCFA (frais de dossier) via Wave sandbox (simulé)**, confirmation automatique et SMS.
- **Avis et notes (1 à 5 étoiles)** sur un professionnel, après un rendez-vous confirmé.
- Signalement anonyme de symptômes et **carte de chaleur épidémiologique** par quartier.
- Agenda des campagnes de vaccination, de dépistage et de sensibilisation, avec rappel par SMS.
- Application installable (PWA) avec mode hors-ligne partiel.

**Professionnel de santé** : inscription, profil (photo, langues, horaires, position), agenda de créneaux, suivi et annulation des rendez-vous.

**Modérateur médical** : validation ou rejet des profils de professionnels et des signalements.

**Admin santé publique** : statistiques, zones à risque, export CSV, gestion des établissements et des campagnes, suppression d'un professionnel référencé (rendez-vous annulés, patients prévenus par SMS).

## Rôles et sécurité

| Rôle | Accès |
|---|---|
| Public | Annuaire, établissements, carte de chaleur, signalement, SOS, campagnes |
| `PATIENT` | Rendez-vous, paiement, avis |
| `PROFESSIONNEL` | Profil, agenda, rendez-vous reçus |
| `MODERATEUR` | `/api/moderation/**` |
| `ADMIN_SANTE` | `/api/admin/**` et modération |

- Authentification **JWT** sans état, mots de passe hachés (BCrypt), contrôle des rôles par route.
- Aucun secret dans le code : tout passe par des variables d'environnement.
- Limitation du nombre d'envois SMS par adresse IP (SOS, signalements, rappels).

## Technologies

| Couche | Outils |
|---|---|
| Backend | Java 21, Spring Boot 4.1, Spring Security (JWT), Spring Data JPA / Hibernate, Lombok, springdoc-openapi (Swagger) |
| Base de données | PostgreSQL 16 |
| Frontend | React, Vite, React Router, Axios, Leaflet, Service Worker (PWA) |
| Tests | JUnit 5, Mockito, AssertJ, JaCoCo (seuil de 60 % de lignes couvertes) |
| Déploiement | Docker (backend), Render, Neon (PostgreSQL), Vercel (frontend) |
| SMS | Mode simulé par défaut, Twilio en option |

## Architecture

```
Navigateur ──► Vercel (React)  ──/api──►  Render (Spring Boot, Docker)  ──►  Neon (PostgreSQL)
                                                  │
                                                  └──► Twilio (SMS, optionnel)
```

Le frontend appelle toujours `/api/...` : Vercel relaie ces appels vers le backend (`frontend/vercel.json`), ce qui évite les problèmes de CORS.

```
xamle-sante/
├── backend/            API Spring Boot (controller, service, repository, model, dto, security)
│   ├── Dockerfile
│   └── src/test/       Tests unitaires et d'intégration
├── frontend/           Application React (pages, components, CSS)
│   └── vercel.json
└── docs/               Diagrammes UML et fichier OpenAPI
```

---

## Installation en local

### Prérequis
- Java 21
- Node.js 20 ou plus récent
- PostgreSQL 16

### 1. Base de données
Crée une base vide nommée `xamle_sante` :
```sql
CREATE DATABASE xamle_sante;
```
Les tables sont créées automatiquement au premier démarrage.

### 2. Configuration locale du backend
Crée le fichier `backend/src/main/resources/application-local.properties` (ignoré par Git, ne le publie jamais) :
```properties
spring.datasource.password=TON_MOT_DE_PASSE_POSTGRES
app.jwt.secret=UNE_CLE_ALEATOIRE_D_AU_MOINS_32_OCTETS
```
Pour générer une clé aléatoire, sous PowerShell :
```powershell
$b = New-Object byte[] 32; (New-Object Security.Cryptography.RNGCryptoServiceProvider).GetBytes($b); [Convert]::ToBase64String($b)
```
L'utilisateur PostgreSQL par défaut est `postgres` (modifiable avec `spring.datasource.username`).

### 3. Démarrer le backend
```bash
cd backend
./mvnw spring-boot:run        # Windows : .\mvnw.cmd spring-boot:run
```
L'API écoute sur http://localhost:8080 et Swagger sur http://localhost:8080/swagger-ui.html.

### 4. Démarrer le frontend
```bash
cd frontend
npm install
npm run dev                   # PowerShell : npm.cmd run dev
```
Le site est disponible sur l'adresse affichée par Vite (en général http://localhost:5173).

### Comptes de démonstration (profil local uniquement)

| Rôle | E-mail | Mot de passe |
|---|---|---|
| Admin santé publique | `admin@xamle.sn` | `Admin@2026` |
| Modérateur médical | `moderateur@xamle.sn` | `Modo@2026` |

Les comptes patient et professionnel se créent depuis la page d'inscription. Avec `app.demo-data=true`, des établissements, campagnes, signalements et professionnels fictifs sont ajoutés au premier démarrage.

---

## Variables d'environnement (production)

Le profil `prod` (`SPRING_PROFILES_ACTIVE=prod`, déjà défini dans le Dockerfile) ne contient aucune valeur secrète. Si une variable obligatoire manque, l'application refuse de démarrer.

| Variable | Obligatoire | Rôle |
|---|---|---|
| `DB_URL` | oui | Adresse JDBC, par exemple `jdbc:postgresql://HOTE/neondb?sslmode=require` |
| `DB_USERNAME` | oui | Utilisateur de la base |
| `DB_PASSWORD` | oui | Mot de passe de la base |
| `JWT_SECRET` | oui | Clé de signature des jetons (32 octets aléatoires minimum) |
| `ADMIN_PASSWORD` | oui | Mot de passe du compte admin créé au démarrage |
| `MODERATEUR_PASSWORD` | oui | Mot de passe du compte modérateur |
| `ADMIN_EMAIL` | non | E-mail admin (défaut `admin@xamle.sn`) |
| `MODERATEUR_EMAIL` | non | E-mail modérateur (défaut `moderateur@xamle.sn`) |
| `DEMO_DATA` | non | `true` (défaut) ajoute des données fictives |
| `SMS_PROVIDER` | non | `log` (défaut, SMS simulés dans les logs) ou `twilio` |
| `APP_SMS_TWILIO_ACCOUNT_SID`, `APP_SMS_TWILIO_AUTH_TOKEN`, `APP_SMS_TWILIO_FROM` | si Twilio | Identifiants Twilio et numéro expéditeur |
| `SWAGGER_ENABLED` | non | `true` (défaut) ; `false` ferme Swagger |
| `PORT` | non | Port d'écoute (défaut `8080`, imposé par l'hébergeur) |

---

## Tests

Depuis le dossier `backend` :
```bash
./mvnw test       # exécute les tests unitaires et d'intégration
./mvnw verify     # idem, puis vérifie la couverture JaCoCo (échec si moins de 60 % des lignes)
```
Le rapport de couverture se trouve dans `backend/target/site/jacoco/index.html`.

- **Tests unitaires** (Mockito) : services (rendez-vous, paiement, créneaux, SOS, signalements, campagnes, statistiques, photos…), sécurité (JWT, filtre, utilisateurs), utilitaires.
- **Test d'intégration** : démarrage complet du contexte Spring contre PostgreSQL (`XamleApplicationTests`).

## Documentation de l'API

- Swagger UI : `/swagger-ui.html` (en local : http://localhost:8080/swagger-ui.html).
- Spécification OpenAPI 3 : `docs/openapi.yaml`, importable dans Postman (**Import → File**).
- Diagrammes UML : voir la section « Diagrammes UML » ci-dessous.

Résumé des routes :

| Préfixe | Description | Accès |
|---|---|---|
| `/api/auth` | Inscription et connexion | Public |
| `/api/specialistes`, `/api/etablissements` | Annuaire, détail, photo, avis, créneaux libres | Public (lecture) |
| `/api/sos` | Alerte SOS et SMS de position | Public |
| `/api/signalements` | Signalement, carte de chaleur, quartiers | Public |
| `/api/campagnes` | Liste des campagnes et abonnement au rappel | Public |
| `/api/patient` | Rendez-vous, paiement, avis | Patient |
| `/api/professionnel` | Profil, photo, créneaux, rendez-vous | Professionnel |
| `/api/moderation` | Validation des profils et des signalements | Modérateur, admin |
| `/api/admin` | Statistiques, export CSV, campagnes, suppression d'un professionnel | Admin |
| `/api/health` | Vérification de santé | Public |

---
## Diagrammes UML

### Cas d'utilisation
![Diagramme de cas d'utilisation](docs/uml/cas-utilisation.png)

### Classes
![Diagramme de classes](docs/uml/classes.png)

### Séquence : réservation et paiement
![Diagramme de séquence de la réservation et du paiement](docs/uml/sequence-paiement.png)

### Séquence : SOS
![Diagramme de séquence du SOS](docs/uml/sequence-sos.png)

### Séquence : validation d'un profil professionnel
![Diagramme de séquence de la validation d'un profil](docs/uml/sequence-validation.png)

### Séquence : avis d'un patient
![Diagramme de séquence des avis](docs/uml/sequence-avis.png)

### Séquence : suppression d'un professionnel
![Diagramme de séquence de la suppression d'un professionnel](docs/uml/sequence-suppression.png)

### Séquence : connexion (JWT)
![Diagramme de séquence de la connexion](docs/uml/sequence-connexion.png)

---
## Déploiement

| Élément | Service | Réglages |
|---|---|---|
| Base de données | Neon (PostgreSQL 16, région Frankfurt) | Connexion directe, sans pooling |
| Backend | Render, Web Service Docker | Branche `develop`, Root Directory `backend`, variables d'environnement ci-dessus |
| Frontend | Vercel | Root Directory `frontend`, preset Vite, branche `develop` |

Après une modification du backend : `git push`, puis **Manual Deploy → Deploy latest commit** sur Render. Le frontend se redéploie automatiquement à chaque `git push` sur Vercel.

## Organisation Git

- `main` : version stable livrée.
- `develop` : intégration, branche déployée.
- `feature/...`, `fix/...`, `docs/...` : une branche par fonctionnalité, fusionnée dans `develop`.

## Limites connues

- **Paiement** : le règlement Wave est **simulé** (mode sandbox, fournisseur `WAVE_SIMULE`, frais de dossier de 1 000 FCFA). Le passage en réel demande l'API Wave Checkout, une clé du compte Wave Business et un webhook de confirmation.
- **SMS** : simulés par défaut (le message apparaît dans les logs). Avec `SMS_PROVIDER=twilio`, un compte d'essai n'envoie qu'aux numéros vérifiés.
- **Hébergement gratuit** : démarrage à froid d'environ une minute sur Render.