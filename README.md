<div align="center">

# 🏨 Sistema de Reservas de Hotel

### Encuentra tu próximo destino y administra tus reservas desde un solo lugar 🌴

[![Java](https://img.shields.io/badge/Java-26-orange?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.6-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://maven.apache.org/)

</div>

---

## 🌟 Sobre el proyecto

Aplicación web para explorar un catálogo de hoteles y gestionar reservas. Cuenta con una interfaz web, una API REST construida con Spring Boot y almacenamiento de datos en PostgreSQL.

## ✨ Funcionalidades

| Función | Descripción |
|---|---|
| 🏝️ Catálogo | Muestra hoteles, ubicaciones, calificaciones y precios de referencia. |
| 📝 Reservas | Guarda los datos del huésped y sus fechas de estancia. |
| 📋 Consulta | Muestra las reservas registradas en la base de datos. |
| ❌ Cancelación | Permite cancelar una reserva usando su ID. |
| 📖 API Docs | Documentación interactiva de la API con Swagger UI. |
| 👤 Usuarios | Incluye rutas de ejemplo para inicio de sesión, registro y perfil. |

> ℹ️ Las rutas de inicio de sesión, registro y perfil son demostrativas; todavía no validan usuarios contra una base de datos.

## 🧰 Tecnologías

| Tecnología | Uso |
|---|---|
| ☕ Java 26 | Lenguaje de programación |
| 🍃 Spring Boot 4.0.6 | Aplicación y API REST |
| 🗄️ Spring Data JPA | Persistencia de datos |
| 🐘 PostgreSQL | Base de datos |
| 🎨 HTML y CSS | Interfaz web |
| 📦 Maven Wrapper | Compilación y ejecución |

## 📂 Estructura del proyecto

```text
reservas/
├── src/
│   ├── main/
│   │   ├── java/com/hoteles/reservas/
│   │   │   ├── controller/       # Rutas de la API
│   │   │   ├── model/            # Entidad Reserva
│   │   │   ├── repository/       # Acceso a datos
│   │   │   └── ReservasApplication.java
│   │   └── resources/
│   │       ├── static/           # Página web, CSS y recursos
│   │       └── application.properties
│   └── test/                     # Pruebas
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## ⚙️ Requisitos

- ☕ JDK 26
- 🐘 PostgreSQL
- 🗃️ Una base de datos llamada `hotel_db`

## 🚀 Instalación y ejecución

### 1. Clona el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd hotel/reservas
```

### 2. Crea la base de datos

En PostgreSQL, ejecuta:

```sql
CREATE DATABASE hotel_db;
```

### 3. Configura la conexión

Edita `src/main/resources/application.properties` y coloca los datos de tu PostgreSQL:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/hotel_db
spring.datasource.username=TU_USUARIO
spring.datasource.password=TU_CONTRASENA
```

> 🔐 Mantén tus contraseñas privadas y evita subir credenciales reales al repositorio.

La aplicación usa el puerto `8082` por defecto. Puedes cambiarlo en `application.properties`.

### 4. Inicia la aplicación

**Windows (PowerShell):**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux o macOS:**

```bash
chmod +x ./mvnw
./mvnw spring-boot:run
```

### 5. Abre la aplicación

| Recurso | Dirección |
|---|---|
| 🏨 Aplicación web | [http://localhost:8082](http://localhost:8082) |
| 📖 Swagger UI | [http://localhost:8082/swagger-ui/index.html](http://localhost:8082/swagger-ui/index.html) |

## 🔌 Endpoints de la API

Todas las rutas usan el prefijo `/api`.

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/reservas/guardar` | Guarda una reserva nueva. |
| `GET` | `/api/reservas/listar` | Lista las reservas guardadas. |
| `DELETE` | `/api/reservas/cancelar/{id}` | Cancela una reserva por su ID. |
| `GET` | `/api/services` | Muestra los servicios de ejemplo. |
| `POST` | `/api/login` | Simula el inicio de sesión. |
| `POST` | `/api/register` | Simula el registro de una cuenta. |
| `GET` | `/api/profile/{id}` | Devuelve un perfil de ejemplo. |

### 📨 Ejemplo: crear una reserva

Envía este JSON a `POST /api/reservas/guardar`:

```json
{
  "hotel": "Acapulco Mar Azul",
  "nombreCliente": "Ana López",
  "correoCliente": "ana@example.com",
  "fechaIngreso": "2026-12-10",
  "fechaSalida": "2026-12-12"
}
```

## 🧪 Ejecutar las pruebas

**Windows (PowerShell):**

```powershell
.\mvnw.cmd test
```

**Linux o macOS:**

```bash
./mvnw test
```

## 🗃️ Base de datos

Las reservas se guardan en la tabla `reservas`. Hibernate actualiza el esquema automáticamente al iniciar la aplicación.

## 📄 Licencia

Este proyecto todavía no especifica una licencia.

---

<div align="center">

### 🌊 ¡Gracias por visitar el proyecto! 🌴

Hecho con ☕ y muchas ganas de viajar ✈️

</div>
