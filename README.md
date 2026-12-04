# API REST de Artículos - Java, Spring Boot y MySQL

## Descripción

Este proyecto consiste en el desarrollo de una API REST para administrar artículos mediante operaciones CRUD (Crear, Leer, Actualizar y Eliminar).

La aplicación fue desarrollada utilizando Java y Spring Boot, con persistencia de datos en MySQL mediante Spring Data JPA e Hibernate.

## Aclaración sobre el desarrollo

Por motivos personales y laborales que limitaron el tiempo disponible para desarrollar un proyecto desde cero, se tomó como punto de partida el ejemplo proporcionado por la profesora y trabajado durante las clases. A partir de este, se realizaron modificaciones en los datos y pruebas prácticas para profundizar la comprensión del funcionamiento de una API REST y sus operaciones CRUD.

## Tecnologías utilizadas

- Java 17
- Spring Boot 3.2.5
- Maven
- Spring Web
- Spring Data JPA
- Hibernate
- MySQL 8
- Postman

## Estructura del proyecto

El backend está organizado en las siguientes capas:

- **Controller:** recibe y gestiona las solicitudes HTTP.
- **Model:** contiene la entidad Articulo.
- **Repository:** administra el acceso a los datos mediante JpaRepository.
- **Service:** define las operaciones disponibles.
- **ServiceImpl:** implementa la lógica de negocio.

## Requisitos previos

Para ejecutar el proyecto se necesita:

- JDK 17 o superior.
- MySQL Server 8 o superior.
- Un entorno de desarrollo como IntelliJ IDEA, Eclipse o Visual Studio Code.
- Postman para probar los endpoints.

## Configuración de la base de datos

Primero, crear la base de datos en MySQL:

```sql
CREATE DATABASE articulos_db;
```

Luego, ejecutar el script `articulos_db .sql` incluido en el repositorio, si se desea cargar los datos iniciales.

La aplicación utiliza la siguiente configuración en `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/articulos_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

server.port=8080
```

Por motivos de seguridad, la contraseña de MySQL no se encuentra escrita directamente en el archivo de configuración. En su lugar, se utiliza la variable de entorno DB_PASSWORD, que debe configurarse con la contraseña correspondiente al usuario de MySQL antes de iniciar la aplicación.

## Ejecución del proyecto

1. Clonar el repositorio:

```bash
git clone https://github.com/Franqito73/Franco_Picini_Final_Java_26223.git
```

2. Ingresar a la carpeta del backend:

```bash
cd Franco_Picini_Final_Java_26223/articulo-api-mysql-funcional
```

3. Configurar la variable de entorno `DB_PASSWORD`.

4. Ejecutar la aplicación desde la clase `ArticuloApiApplication.java` o mediante Maven:

```bash
mvn spring-boot:run
```

La API estará disponible en:

`http://localhost:8080`

## Endpoints disponibles

La ruta principal es:

`/api/articulos`

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/api/articulos` | Listar todos los artículos |
| GET | `/api/articulos/{id}` | Buscar artículo por ID |
| POST | `/api/articulos` | Registrar un artículo |
| PUT | `/api/articulos/{id}` | Modificar un artículo |
| DELETE | `/api/articulos/{id}` | Eliminar un artículo |

## Ejemplos de solicitudes

### Crear artículo (POST)

```json
{
  "nombre": "Notebook",
  "precio": 850000
}
```

### Modificar artículo (PUT)

```json
{
  "nombre": "Notebook Actualizada",
  "precio": 900000
}
```

## Pruebas con Postman

En el repositorio se incluye la colección:

`API_Articulos_MySQL_Coleccion.postman_collection.json`

Para utilizarla:

1. Abrir Postman.
2. Seleccionar Import.
3. Importar el archivo JSON de la colección.
4. Configurar las variables necesarias.
5. Ejecutar las solicitudes para comprobar el funcionamiento de la API.

Se realizaron pruebas de creación, consulta, modificación y eliminación de artículos, incluyendo casos de registros inexistentes, persistencia de datos y consulta de una tabla vacía.

## Video demostrativo

Enlace al video de demostración:

https://www.youtube.com/watch?v=ZLPUlU8p_1Q

## Autor

Franco Picini

Proyecto desarrollado como entrega final del curso de Java Backend.
