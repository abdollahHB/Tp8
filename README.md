# TP 8 : Spring @RestController

## Architecture Microservices : Conception, Déploiement et Orchestration

---

## Objectif du TP

Créer un service REST complet avec Spring Boot, exposant des endpoints JSON et XML, intégrant Swagger pour la documentation, et testable avec Curl, Postman et l'interface Swagger UI.

---

## Description du projet

Ce projet est une API REST Spring Boot pour la gestion de comptes bancaires. L'API permet de gérer des comptes bancaires avec les opérations CRUD (Create, Read, Update, Delete). Elle supporte plusieurs formats de réponse (JSON et XML) grâce à la négociation de contenu.

---

## Étapes du TP

### Étape 1 : Création du projet avec Spring Initializr

Dépendances requises :

- Spring Web
- Spring Data JPA
- H2 Database
- Lombok
- Spring Boot DevTools

---

### Étape 2 : Configuration de la base H2

Configuration du fichier `application.properties`.

---

### Étape 3 : Définition de l'entité JPA

Création de l'entité `Compte`.

---

### Étape 4 : Définition de l'énumération TypeCompte

Enum : `COURANT` / `EPARGNE`.

---

### Étape 5 : Dépôt JPA (Repository)

Interface `CompteRepository`.

---

### Étape 6 : Initialisation des données

Création d'un CommandLineRunner.

---

### Étape 7 : Création du REST Controller

Endpoints :

- `GET /banque/comptes` - Récupérer la liste de tous les comptes
- `GET /banque/comptes/{id}` - Récupérer un compte par son ID
- `POST /banque/comptes` - Créer un nouveau compte
- `PUT /banque/comptes/{id}` - Mettre à jour un compte existant
- `DELETE /banque/comptes/{id}` - Supprimer un compte

---

### Étape 8 : Intégration de Swagger

Swagger UI accessible via : `http://localhost:8082/swagger-ui/index.html`

![Swagger UI](images/swagger-ui.png)

---

### Étape 9 : Support JSON et XML

Configurer les Produces/Consumes pour permettre la négociation de contenu entre JSON et XML.

---

### Étape 10 : Lancement de l'application

Exécution via l'IDE ou commande Maven :

```bash
mvn spring-boot:run
```

L'API sera disponible sur `http://localhost:8082`

---

### Étape 11 : Tests (Curl, Postman & Swagger)

#### Exemple Curl (GET JSON)

```bash
curl -X GET "http://localhost:8082/banque/comptes" -H "Accept: application/json"
```

![Exemple curl JSON](images/curl-json.png)

#### Exemple Curl (GET XML)

```bash
curl -X GET "http://localhost:8082/banque/comptes" -H "Accept: application/xml"
```

![Exemple curl XML](images/curl-json.png)

#### Exemple Postman

- Sélectionner GET /banque/comptes
- Choisir le Header : `Accept: application/json` ou `application/xml`

![Postman GET Request](images/postman-1.png)

![Postman GET Request 2](images/postman-2.png)

#### Interface Swagger UI

Permet :

- d'exécuter les requêtes
- d'afficher les réponses au format JSON/XML

---

### Étape 12 : À retenir

- Utilisation de Spring Boot pour exposer un service REST
- Gestion JSON/XML automatique via Jackson
- Tests via Curl, Postman et Swagger
- H2 pour une base mémoire simple

---

## Format des données

### Exemple de compte (JSON)

```json
{
  "id": 1,
  "solde": 1594.630924853341,
  "dateCreation": "2025-11-04",
  "type": "EPARGNE"
}
```

### Types de comptes

- `EPARGNE` - Compte épargne
- `COURANT` - Compte courant

---

## Technologies utilisées

- Spring Boot
- Spring Web
- Spring Data JPA
- H2 Database
- Lombok
- Jackson (pour la sérialisation JSON/XML)
- Swagger/OpenAPI (pour la documentation)
- Spring Boot DevTools

---

## Démarrage

1. Cloner le projet
2. Exécuter `mvn spring-boot:run`
3. L'API sera disponible sur `http://localhost:8082`
4. Accéder à Swagger UI : `http://localhost:8082/swagger-ui/index.html`
