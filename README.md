# AE-1473 Exam 1

API REST desarrollada con Spring Boot y Kotlin para gestionar libros, aplicando arquitectura en capas.

## Tecnologías utilizadas

- Kotlin
- Spring Boot
- Spring Data JPA
- H2 Database
- Gradle

## Estructura del proyecto

```
src/main/kotlin/com/pucetec/ae1473exam1
├── controllers
├── services
├── repositories
├── entities
└── dto
```

## Endpoints

### Crear libro

POST

```
http://localhost:8787/api/books
```

Ejemplo:

```json
{
  "title": "  el principito  ",
  "author": "antoine de saint-exupery",
  "priceUsd": 10.0
}
```

### Obtener todos los libros

GET

```
http://localhost:8787/api/books
```

## Archivos incluidos

- questions.md
- ae-1473-david-salomon.postman_collection.json