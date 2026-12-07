# Garazy – Gestion de parking (Frontend Angular 20)

Application web SPA moderne de gestion de parking développée en **Angular 20** (architecture zoneless, standalone components, typage strict TypeScript) et connectée à l'API REST Spring Boot existante.

---

## 1. Comptes de démonstration pour le jury

| Rôle | Email | Mot de passe | Accès principaux |
| :--- | :--- | :--- | :--- |
| **Administrateur** | `admin@parking.com` | `admin123` | Accès complet (Dashboard, Places, Véhicules, Utilisateurs, Réservations, Abonnements, Entrées/Sorties) |
| **Manager** | `manager@parking.com` | `manager123` | Gestion globale (suppression des utilisateurs : ADMIN seul) |
| **Opérateur** | `operator@parking.com` | `operator123` | Entrées/Sorties, places, véhicules, tableau de bord |
| **Utilisateur** | `user@parking.com` | `user123` | Consultation des places disponibles, mes réservations, mon abonnement |

---

## 2. Tableau de conformité Frontend ↔ Backend (API REST)

| Domaine / Fonctionnalité | Endpoints REST Spring Boot | Composant / Service Angular | Rôles autorisés |
| :--- | :--- | :--- | :--- |
| **Authentification** | `POST /api/auth/login`, `GET /api/auth/me` | `AuthService`, `Login` | Tous |
| **Tableau de bord** | `GET /api/dashboard/stats` | `Dashboard`, `DashboardService` | ADMIN, MANAGER, OPERATOR |
| **Places** | `GET/POST/PUT/DELETE /api/parking/spaces`, `/available` | `Places`, `FormulairePlace`, `PlaceService` | Tous (GET), ADMIN/MANAGER/OPERATOR (écriture), ADMIN/MANAGER (suppression) |
| **Véhicules** | `GET/POST/PUT/DELETE /api/vehicules` | `Vehicules`, `FormulaireVehicule`, `VehiculeService` | GESTION (ADMIN, MANAGER, OPERATOR) |
| **Utilisateurs** | `GET/POST/PUT/DELETE /api/utilisateurs` | `Utilisateurs`, `FormulaireUtilisateur`, `UtilisateurService` | ADMIN, MANAGER (suppression : ADMIN seul) |
| **Réservations** | `GET/POST/DELETE /api/reservations`, `PATCH /{id}/confirmer`, `/{id}/annuler`, `/{id}/terminer` | `Reservations`, `FormulaireReservation`, `ReservationService` | ADMIN, MANAGER, USER |
| **Abonnements** | `GET/POST/PUT/DELETE /api/subscriptions`, `/active`, `PATCH /{id}/resilier` | `Abonnements`, `FormulaireAbonnement`, `AbonnementService` | ADMIN, MANAGER, USER (Lecture) |
| **Exploitation** | `GET /api/parking/entries`, `POST /api/parking/entries`, `POST /api/parking/exits`, `/billing/{id}`, `/occupancy`, `/revenue` | `EntreesSorties`, `RechercheVehicule`, `EntreeSortieService` | ADMIN, MANAGER, OPERATOR |

---

## 3. Lancement

### Prérequis
- **Node.js** et **Angular CLI 20** (projet en Angular 20, `@angular/cli` 20 en `devDependencies`)
- **JDK 17** et **Maven** pour le backend Spring Boot

### Backend (API sur http://localhost:8080, profil dev)
```bash
# Depuis le dossier du backend Spring Boot (profil dev = profil par défaut)
mvn spring-boot:run
```

### Frontend
```bash
# Depuis ce dossier
npm install
ng serve
```
Puis ouvrir `http://localhost:4200`.

### Build de production
```bash
ng build
```
Les fichiers optimisés sont générés dans `dist/parking`.

### Tests unitaires
```bash
ng test
# variante sans navigateur :
npx ng test --watch=false --browsers=ChromeHeadless
```

---

## 4. Dépannage

| Symptôme | Cause | Solution |
| :--- | :--- | :--- |
| **« Failed to fetch »** | Le backend est arrêté | Relancer le backend : `mvn spring-boot:run` |
| **Erreur CORS** | L'origine du frontend n'est pas autorisée par le backend | Lancer le frontend sur l'origine autorisée (`app.cors.allowed-origins`, par défaut `http://localhost:4200`) |
| **401** | Jeton expiré ou absent | Se reconnecter (l'intercepteur redirige vers `/login`) |
# tournoisAngular
