# LAB2 — API REST de gestion des produits

Cette application est une API REST développée avec **Java 21**, **Spring Boot 4** et **Maven**. Elle permet de créer, consulter, rechercher, modifier et supprimer des produits.

Les données sont stockées temporairement en mémoire dans une `ConcurrentHashMap`. Elles sont donc supprimées à chaque redémarrage de l’application.

## Fonctionnalités

- création d’un produit ;
- affichage de tous les produits ;
- recherche d’un produit par nom, sans distinction entre majuscules et minuscules ;
- consultation d’un produit par son identifiant ;
- modification et suppression d’un produit ;
- validation des données reçues ;
- refus des quantités supérieures à 1000 ;
- gestion centralisée des erreurs `400 Bad Request` et `404 Not Found`.

## Prérequis

Avant de lancer le projet, installer :

- JDK 21 ;
- Maven 3.6 ou une version plus récente ;
- Postman, facultatif mais recommandé pour tester l’API.

Vérifier les versions installées :

```bash
java -version
mvn -version
```

Les deux commandes doivent indiquer que Maven utilise bien Java 21.

## Lancer le projet

Ouvrir un terminal dans le dossier du projet :

```bash
cd lab2-springboot
```

Télécharger les dépendances, compiler le projet et exécuter les tests :

```bash
mvn clean test
```

Démarrer ensuite l’application :

```bash
mvn spring-boot:run
```

Lorsque le message `Started ProductApiApplication` apparaît, l’API est accessible à l’adresse suivante :

```text
http://localhost:8080
```

Pour arrêter l’application, utiliser `Ctrl+C` dans le terminal.

## Tester avec Postman

1. Démarrer l’application avec `mvn spring-boot:run`.
2. Dans Postman, cliquer sur **Import**.
3. Importer le fichier `postman/LAB2-Product-API.postman_collection.json`.
4. Ouvrir la collection **LAB2 - API Produits Spring Boot**.
5. Exécuter les requêtes dans l’ordre indiqué, de 1 à 9.

La collection utilise `http://localhost:8080` comme URL de base. La création sauvegarde automatiquement l’identifiant du produit dans la variable `productId`. La suppression doit donc être exécutée en dernier.

## Captures d’écran — exécution dans l’ordre

### 1. Créer un produit

La requête `POST /api/products` crée un produit et renvoie le statut `201 Created`.

![Création d’un produit avec le statut 201 Created](<screenShots/Screenshot 2026-12-12 at 11.12.42.png>)

### 2. Lister les produits

La requête `GET /api/products` renvoie la liste des produits avec le statut `200 OK`.

![Liste des produits avec le statut 200 OK](<screenShots/Screenshot 2026-12-12 at 11.13.06.png>)

### 3. Rechercher un produit par nom

La requête `GET /api/products/search?name=Ordinateur` effectue une recherche partielle et insensible à la casse.

![Recherche d’un produit par nom](<screenShots/Screenshot 2026-12-12 at 11.13.55.png>)

### 4. Consulter un produit par son identifiant

La requête `GET /api/products/1` renvoie le produit correspondant.

![Consultation du produit créé](<screenShots/Screenshot 2026-12-12 at 11.14.31.png>)

### 5. Modifier un produit

La requête `PUT /api/products/1` met à jour le produit et renvoie sa nouvelle représentation.

![Modification d’un produit avec PUT](<screenShots/Screenshot 2026-12-12 at 11.15.08.png>)

### 6. Refuser une quantité supérieure à 1000

Une quantité égale à `1001` déclenche l’exception métier et renvoie `400 Bad Request`.

![Refus d’une quantité supérieure à 1000](<screenShots/Screenshot 2026-12-12 at 11.15.40.png>)

### 7. Rejeter des données invalides

Un nom vide, un prix négatif et une quantité négative produisent des messages de validation par champ.

![Validation des données invalides](<screenShots/Screenshot 2026-12-12 at 11.16.04.png>)

### 8. Retourner 404 pour un produit inconnu

La consultation d’un identifiant inexistant renvoie le statut `404 Not Found`.

![Produit introuvable avec le statut 404](<screenShots/Screenshot 2026-12-12 at 11.16.19.png>)

### 9. Supprimer le produit

La requête `DELETE /api/products/1`, exécutée en dernier, supprime le produit et renvoie `204 No Content`.

![Suppression du produit avec le statut 204 No Content](<screenShots/Screenshot 2026-12-12 at 11.16.52.png>)

## Endpoints disponibles

| Méthode | Endpoint | Description | Réponse attendue |
|---|---|---|---|
| `POST` | `/api/products` | Créer un produit | `201 Created` |
| `GET` | `/api/products` | Lister les produits | `200 OK` |
| `GET` | `/api/products/search?name=...` | Rechercher par nom | `200 OK` |
| `GET` | `/api/products/{id}` | Consulter un produit | `200 OK` ou `404 Not Found` |
| `PUT` | `/api/products/{id}` | Modifier un produit | `200 OK` |
| `DELETE` | `/api/products/{id}` | Supprimer un produit | `204 No Content` |

Exemple de corps JSON pour les requêtes `POST` et `PUT` :

```json
{
  "name": "Ordinateur Portable",
  "description": "Laptop 15 pouces",
  "price": 1200.50,
  "quantity": 10
}
```

Contraintes appliquées :

- `name` est obligatoire ;
- `price` doit être strictement positif ;
- `quantity` doit être positive ou nulle ;
- `quantity` ne peut pas dépasser 1000.

## Architecture du projet

```text
src/main/java/com/example/productapi/
├── controller/       # Endpoints REST
├── dto/              # Objets d’entrée et de sortie
├── exception/        # Exceptions et gestion globale des erreurs
├── model/            # Modèle Product
├── repository/       # Stockage temporaire en mémoire
└── service/          # Logique métier
```

## Dépannage

### Maven utilise une mauvaise version de Java

Si Maven affiche `release version 21 not supported`, vérifier la version réellement utilisée :

```bash
mvn -version
```

La ligne `Java version` doit afficher Java 21. Si plusieurs JDK sont installés, configurer `JAVA_HOME` vers le JDK 21 avant de relancer Maven.

### Le port 8080 est déjà utilisé

Lancer l’application sur un autre port :

```bash
mvn spring-boot:run -Dspring-boot.run.arguments=--server.port=8081
```

Il faut alors remplacer l’URL de base de la collection Postman par `http://localhost:8081`.

### Postman ne reçoit aucune réponse

Vérifier que l’application est toujours active dans le terminal et tester directement :

```bash
curl http://localhost:8080/api/products
```
