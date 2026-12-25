# Trois API produit

    docker compose up --build

| API | Documentation |
|---|---|
| Spring | http://localhost:8081/swagger-ui.html |
| Express | http://localhost:8082/api-docs |
| Laravel | http://localhost:8083/api/documentation |

Tests Postman (avec `spring`, `express` ou `laravel`) :

    npm install -g newman newman-reporter-html
    newman run collection.json -e spring.postman_environment.json --reporters cli,html --reporter-html-export report.html

Tests unitaires :

    cd product-api-express && npm install && npm test
    docker compose exec laravel-api php artisan test
    # Spring : exécutés par `mvn package` pendant la construction de l'image

Le projet Laravel est créé pendant la construction Docker ; `overlay/` contient le code ajouté.
