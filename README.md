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
<img width="774" height="322" alt="image" src="https://github.com/user-attachments/assets/a284f761-526c-4e95-acf9-ce2b4f82e049" />
<img width="774" height="399" alt="image" src="https://github.com/user-attachments/assets/b08ccca7-d593-4ce4-aa9e-24cf5783bd85" />

