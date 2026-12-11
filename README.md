# API Libros Java

Aplicación de consola que consulta el catálogo público de Gutendex. El menú permite listar resultados, buscar libros por título y mostrar un top de libros; los datos JSON se convierten a modelos Java.

## Tecnologías

- Java 17 y Spring Boot 3.5.0.
- Jackson para procesar JSON.
- Maven Wrapper incluido.

## Requisitos y ejecución

Se requiere JDK 17 y conexión a Internet para las consultas al servicio externo. No se configura una base de datos en este proyecto.

```bash
./mvnw spring-boot:run
```

Pruebas:

```bash
./mvnw test
```

## Estructura

- `src/main/java/.../modelos/`: modelos de libros, autores y respuestas.
- `src/main/java/.../service/`: consumo HTTP y conversión JSON.
- `src/main/java/.../template/`: menú interactivo.
- `src/test/`: pruebas de aplicación.
