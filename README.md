# FitClub

- Sistema académico full-stack (web + móvil) para la gestión de un **centro deportivo**: socios, planes, membresías, instructores, clases, horarios, reservas, asistencia, notificaciones y reportes de ocupación.
- **Proyecto PA-08 — Membresías, Clases y Reservas de Centro Deportivo** · Programación Aplicada · Gestión 2026-2.
- Arquitectura de punta a punta: **React (web) y React Native (móvil) → API REST con JWT → Spring Boot (hexagonal) → PostgreSQL con Flyway**.

## 📱 Descargar APK

| | |
|---|---|
| **Descarga** | [**FitClub-v1.0.1.apk**](https://github.com/Javier758-ux/FitClub/releases/download/v1.0.1/FitClub-v1.0.1.apk) · [página del release](https://github.com/Javier758-ux/FitClub/releases/tag/v1.0.1) |
| **Versión** | 1.0.1 (versionCode 2) · paquete `com.fitclub.mobilev3` · 94,7 MB |
| **Requisitos** | Android 7.0 o superior |
| **Servidor** | Se conecta por defecto al backend de Render (`https://fitclub-dv4o.onrender.com/api`) |

Para instalarla: descargar el archivo en el celular, abrirlo y permitir instalar apps de esta fuente. Si había otra versión de FitClub instalada, desinstalarla primero.

## 1. Problema

- Un centro deportivo que controla socios, membresías, clases y reservas en planillas, cuadernos o mensajería no tiene una fuente única y validada de quién puede entrenar, qué clases tienen cupo ni quién asistió.
- Es fácil duplicar socios, reservar clases llenas, permitir que un socio sin membresía vigente reserve, asignar a un instructor dos clases a la misma hora o perder el historial de cambios de una membresía.
- No hay visibilidad rápida de la ocupación de las clases ni comunicación ordenada con los socios.

## 2. Objetivo del MVP

- Construir una solución web y móvil que permita administrar socios, planes, membresías, instructores, clases, horarios, reservas, asistencia, notificaciones y métricas de ocupación, respetando las reglas de negocio del centro deportivo y **sin procesar cobros reales**.

## 3. Actores principales

| Actor | Responsabilidad |
|---|---|
| **Administrador** | Configura catálogos (planes, clases, instructores, horarios), usuarios y supervisa toda la operación. |
| **Recepción** | Opera el día a día: registra socios, membresías, reservas y asistencia. |
| **Instructor** | Consulta sus horarios y clases, y registra la asistencia de sus alumnos. |
| **Socio** | Consulta sus membresías, reserva o cancela clases y revisa sus notificaciones (autoservicio, principalmente desde la app móvil). |

Los cuatro actores existen como roles del sistema (`ADMINISTRADOR`, `RECEPCION`, `INSTRUCTOR`, `SOCIO`) y los permisos se resuelven con **JWT** en el backend.

## 4. Alcance

### 4.1 Módulos implementados

| Módulo | Qué permite |
|---|---|
| **Autenticación y usuarios** | Login con JWT (`/api/auth/login`), perfil actual (`/api/auth/me`), gestión de usuarios y roles, vínculo usuario ↔ socio/instructor. |
| **Socios** | Registrar, listar, buscar, consultar, editar y subir foto del socio. |
| **Planes** | Catálogo de planes (CRUD). |
| **Membresías** | Registrar, consultar, suspender, reactivar y cancelar; el socio consulta las suyas (`/mias`). |
| **Historial de membresía** | Auditoría de cada cambio de estado de una membresía (fecha y usuario). |
| **Instructores** | CRUD de instructores. |
| **Clases** | CRUD de clases con cupo máximo. |
| **Horarios** | Programación de clases por instructor, sin solapamientos; el instructor consulta los suyos (`/mios`). |
| **Reservas** | Reservar, cancelar (con marca de cancelación tardía), listar por socio y por horario; autoservicio del socio (`/mias`). |
| **Asistencia** | Registro de asistencia sobre reservas válidas; vista del instructor (`/mis-clases`). |
| **Notificaciones** | Avisos a socios y marcado como leído. |
| **Reportes** | Ocupación por horario y por clase. |
| **Salud** | `GET /api/health` para verificar que la API está arriba. |

### 4.2 Reglas de negocio implementadas

| ID | Regla | Dónde se valida |
|---|---|---|
| RN-01 | Una membresía tiene fecha de inicio/fin y estado. | `membresia` + `historialmembresia` |
| RN-02 | Sólo socios con membresía vigente pueden reservar clases restringidas. | `ReservaClaseService` / `MembresiaService` |
| RN-03 | Cada clase tiene cupo máximo y no admite sobre-reserva. | `ClaseService` / `ReservaClaseService` |
| RN-04 | No se permiten reservas duplicadas del mismo socio para una clase. | `ReservaDuplicadaException` |
| RN-05 | La asistencia sólo se registra sobre reservas válidas. | `AsistenciaService` (`AsistenciaDuplicadaException`) |
| RN-06 | Las cancelaciones tardías se marcan (sin cobro). Límite configurable: `fitclub.reserva.limite-cancelacion-horas=2`. | `ReservaClase` |
| RN-07 | Un instructor no puede tener clases solapadas. | `InstructorHorarioSolapadoException` |
| RN-08 | No se procesan pagos reales ni información bancaria. | Decisión de alcance |

### 4.3 Manejo de errores

Respuestas consistentes desde `GlobalExceptionHandler`: **400** (datos inválidos), **401/403** (sin sesión / sin permiso), **404** (no existe), **409** (conflicto: email duplicado, reserva duplicada, cupo lleno, horario solapado) y **500**.

## 5. Fuera de alcance

- **Procesamiento de pagos reales** e información bancaria: prohibido por las reglas del proyecto. El sistema registra precios, pero no cobra.
- Facturación fiscal.
- Control de acceso físico (torniquetes, lectores biométricos o QR en puerta).
- Envío real de correos/SMS/push: las notificaciones se gestionan dentro del sistema.

Cualquier exclusión adicional debe registrarse como supuesto o decisión del proyecto y validarse con el docente.

## 6. Stack del proyecto

| Capa | Tecnología |
|---|---|
| Backend | Java 21 + Spring Boot 4 · arquitectura hexagonal (puertos IN/OUT y adaptadores) · Spring Security + JWT |
| Persistencia | Spring Data JPA / Hibernate (`ddl-auto=validate`) |
| Base de datos | PostgreSQL 17 · schema `fitclub` · migraciones con **Flyway** (V1–V6) |
| Web | React 19 + TypeScript + Vite + React Router |
| Móvil | React Native + TypeScript con Expo (expo-router, SQLite offline, SecureStore) |
| Documentación API | Swagger / OpenAPI (springdoc) |
| Pruebas | Vitest + Testing Library (web), pruebas de dominio (móvil), Postman / Swagger (API) |
| Contenedores / despliegue | Dockerfile del backend (despliegue en Render) · `docker-compose.yml` con PostgreSQL |
| Versionado | Git + GitHub |
| IDEs | IntelliJ IDEA (backend), WebStorm (frontend), DataGrip (base de datos), Android Studio SDK (móvil) |

## 7. Estado actual

- **Backend:** API REST completa de los 10 módulos de PA-08 más autenticación, con arquitectura hexagonal, validación con Jakarta Validation, JWT por roles, auditoría de membresías y de reservas/asistencia, subida de fotos de socios, CORS para el frontend y Swagger.
- **Base de datos:** 11 tablas en el schema `fitclub` creadas por Flyway (`socio`, `plan`, `membresia`, `historial_membresia`, `instructor`, `clase`, `horario_clase`, `reserva_clase`, `asistencia`, `notificacion`, `usuario`).
- **Frontend web:** login, rutas protegidas por rol, dashboard y pantallas de Socios, Planes, Membresías, Instructores, Clases, Horarios, Reservas, Asistencias, Notificaciones, Reportes y Usuarios; formularios validados, búsqueda, filtros, paginación, `ErrorBoundary` y pruebas con Vitest.
- **App móvil (FitClub V3):** login contra el backend, gestión de socios, membresías y usuarios, autoservicio del socio (mis membresías, mis reservas, mis horarios), fotos con cámara, modo offline con SQLite y pantalla de **Diagnóstico** para cambiar la URL del servidor. APK `FitClub-v1.0.1` (Android 7.0 o superior).
- **Despliegue:** backend publicado en Render (`https://fitclub-dv4o.onrender.com/api`), al que apunta la APK por defecto.

## 8. Estructura del repositorio

```text
FitClub/
├── Proyecto Final/                  ← versión que se usa para la demostración
│   ├── Base de datos/
│   │   └── fitclub_bd.sql               tablas (Flyway V1–V6) y datos de ejemplo de la base
│   ├── Backend/
│   │   ├── crear_bd_fitclub.sql         script DataGrip: usuario y base de datos
│   │   ├── corregir_rol_bdfitclub.sql   script DataGrip: agregar atributos al rol existente
│   │   └── Intellij/PruebaFitclub/      Spring Boot (pom.xml, Flyway en src/main/resources/db/migration)
│   ├── Frontend/fitclub-frontend/   React + TypeScript + Vite
│   └── fitclub-mobile/              React Native + Expo
├── Proyecto Parcial/                versiones de los parciales
├── docs/01-vision/                  visión del proyecto
├── Pasos y guías/                   guías del equipo (Git, IntelliJ, DataGrip, Postman, Swagger, hexagonal, defensa)
├── Laboratorios/                    actividades y mapas conceptuales
├── Archivos Profe/                  material entregado por el docente
└── Dockerfile                       imagen del backend para Render
```

## 9. Cómo ejecutarlo en local

### 9.1 Requisitos

- Java 21, Node.js 20+ y npm, PostgreSQL 17 (con su servicio iniciado), IntelliJ IDEA, WebStorm y DataGrip.
- Para la app móvil: un celular Android con **Depuración USB** activada, o un emulador, y `adb` (Android SDK Platform-Tools).

```bash
git clone https://github.com/Javier758-ux/FitClub.git
```

### 9.2 Base de datos (DataGrip)

Parámetros que exige el backend (`application.properties`):

| Parámetro | Valor |
|---|---|
| Host / puerto | `localhost:5432` |
| Base de datos | `newfitclub` |
| Usuario | `bdfitclub` |
| Contraseña | `12345` (sólo desarrollo local) |
| Schema | `fitclub` (lo crea Flyway) |

1. En DataGrip, crear un Data Source PostgreSQL con el usuario **`postgres`** a la base `postgres`.
2. Abrir y ejecutar `Proyecto Final/Backend/crear_bd_fitclub.sql` sentencia por sentencia (Ctrl+Enter). Crea el rol con **LOGIN, SUPERUSER, CREATEDB, CREATEROLE, INHERIT** y la base con `OWNER = bdfitclub`, `ENCODING = 'UTF8'`, `TEMPLATE = template0`.
   - Si el rol ya existía sin esos atributos, ejecutar `corregir_rol_bdfitclub.sql` **conectado como `postgres`** (un rol no puede darse permisos a sí mismo).
3. Crear un segundo Data Source: `localhost:5432`, base `newfitclub`, usuario `bdfitclub`, contraseña `12345`.
4. **No hace falta crear tablas a mano:** Flyway crea el schema `fitclub` y las 11 tablas al arrancar el backend.
5. Para ver las tablas en DataGrip: *Properties → Schemas → marcar `fitclub`* y luego *Refresh*. Por defecto DataGrip sólo muestra `public`.
6. **Sin backend:** para revisar la base por separado, ejecutar [`Proyecto Final/Base de datos/fitclub_bd.sql`](Proyecto%20Final/Base%20de%20datos/fitclub_bd.sql) en una base **vacía**. Crea el schema, las 11 tablas y datos de ejemplo (planes, instructores, clases, horarios, dos socios, membresías y reservas). No usarlo en la base del backend: ahí las tablas las crea Flyway.

### 9.3 Backend (IntelliJ IDEA)

1. Abrir `Proyecto Final/Backend/Intellij/PruebaFitclub` (proyecto Maven, JDK 21).
2. Ejecutar `com.fitclub.PruebaFitclubApplication`.
3. Verificar en consola que Flyway aplicó V1–V6 y `Tomcat started on port 8080`.

| Recurso | URL |
|---|---|
| API | `http://localhost:8080/api` |
| Salud | `http://localhost:8080/api/health` |
| Swagger | `http://localhost:8080/swagger-ui/index.html` |

**Usuario administrador inicial:** `admin@fitclub.com` / `Admin123*` (configurable con `FITCLUB_ADMIN_EMAIL` y `FITCLUB_ADMIN_PASSWORD`).

### 9.4 Frontend (WebStorm)

```bash
cd "Proyecto Final/Frontend/fitclub-frontend"
npm install
npm run dev
```

La aplicación queda en `http://localhost:5173` y usa `VITE_API_URL=http://localhost:8080/api` (ya definido en `.env.development`). Pruebas: `npm run test:run`.

### 9.5 App móvil (APK)

1. Descargar la APK desde el [release v1.0.1](https://github.com/Javier758-ux/FitClub/releases/tag/v1.0.1) e instalarla en el celular (o por USB):
   ```bash
   adb install -r FitClub-v1.0.1.apk
   ```
2. Por defecto la app usa el servidor de Render. Para usar el **backend local** por el cable USB:
   ```bash
   adb reverse tcp:8080 tcp:8080
   ```
   y en la app ir a **Configurar servidor / Diagnóstico API** → `http://localhost:8080/api`.
   - En el emulador de Android la URL es `http://10.0.2.2:8080/api`.
   - Por Wi-Fi: `http://<IP-de-la-PC>:8080/api` (misma red y puerto 8080 permitido en el firewall).
3. Iniciar sesión en **Área protegida** con un usuario del sistema.

Para compilar la app desde el código: `cd "Proyecto Final/fitclub-mobile"`, `npm install`, `npx expo start` (ver `README_V3.md` y `ENTREGA_FINAL.md`).

### 9.6 Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `password authentication failed for user "bdfitclub"` | El rol no existe o la contraseña es otra | Ejecutar `crear_bd_fitclub.sql` como `postgres` |
| `permission denied` al crear rol o base | Se está ejecutando como `bdfitclub` | Cambiar la conexión del script a `postgres` |
| Flyway: `Schema-validation: missing table` | Base vacía con `ddl-auto=validate` sin Flyway | Verificar `spring.flyway.enabled=true` y reiniciar el backend |
| No se ven tablas en DataGrip | Sólo está seleccionado el schema `public` | Properties → Schemas → marcar `fitclub` → Refresh |
| El servicio de PostgreSQL no existe / no arranca | Instalación dañada | Reinstalar PostgreSQL 17 apuntando al mismo *Data Directory* |
| La app móvil no conecta al backend local | Falta el túnel USB o la URL es incorrecta | `adb reverse tcp:8080 tcp:8080` y revisar la URL en Diagnóstico |

## 10. Base de datos y diagrama ER

PostgreSQL, schema `fitclub`, 11 tablas creadas por las migraciones Flyway V1–V6. Es la misma estructura de la base que usa el servidor desplegado en Render.

- **Script completo:** [`Proyecto Final/Base de datos/fitclub_bd.sql`](Proyecto%20Final/Base%20de%20datos/fitclub_bd.sql) (tablas, restricciones y datos de ejemplo).
- **Migraciones:** `Proyecto Final/Backend/Intellij/PruebaFitclub/src/main/resources/db/migration/V1…V6`.

```mermaid
erDiagram
    SOCIO ||--o{ MEMBRESIA : "tiene"
    PLAN ||--o{ MEMBRESIA : "define"
    MEMBRESIA ||--o{ HISTORIAL_MEMBRESIA : "registra cambios"
    CLASE ||--o{ HORARIO_CLASE : "se programa en"
    INSTRUCTOR ||--o{ HORARIO_CLASE : "dicta"
    SOCIO ||--o{ RESERVA_CLASE : "reserva"
    HORARIO_CLASE ||--o{ RESERVA_CLASE : "recibe"
    RESERVA_CLASE ||--o| ASISTENCIA : "genera"
    SOCIO ||--o{ NOTIFICACION : "recibe"
    SOCIO |o--o| USUARIO : "perfil"
    INSTRUCTOR |o--o| USUARIO : "perfil"

    SOCIO {
        bigint id PK
        varchar nombre
        varchar email UK
        varchar telefono
        date fecha_registro
    }
    PLAN {
        bigint id PK
        varchar nombre UK
        varchar descripcion
        numeric precio
        int duracion_dias
    }
    MEMBRESIA {
        bigint id PK
        bigint socio_id FK
        bigint plan_id FK
        date fecha_inicio
        date fecha_fin
        varchar estado
    }
    HISTORIAL_MEMBRESIA {
        bigint id PK
        bigint membresia_id FK
        varchar estado_anterior
        varchar estado_nuevo
        timestamp fecha_cambio
        varchar motivo
        varchar usuario_email
    }
    INSTRUCTOR {
        bigint id PK
        varchar nombre
        varchar email UK
        varchar telefono
        varchar especialidad
    }
    CLASE {
        bigint id PK
        varchar nombre
        varchar descripcion
        int cupo_maximo
    }
    HORARIO_CLASE {
        bigint id PK
        bigint clase_id FK
        bigint instructor_id FK
        date fecha
        time hora_inicio
        time hora_fin
    }
    RESERVA_CLASE {
        bigint id PK
        bigint socio_id FK
        bigint horario_clase_id FK
        timestamp fecha_reserva
        varchar estado
        timestamp fecha_cancelacion
        boolean cancelacion_tardia
        varchar usuario_registro
        varchar usuario_cancelacion
    }
    ASISTENCIA {
        bigint id PK
        bigint reserva_clase_id FK,UK
        timestamp fecha_registro
        boolean presente
        varchar usuario_registro
    }
    NOTIFICACION {
        bigint id PK
        bigint socio_id FK
        varchar titulo
        varchar mensaje
        timestamp fecha_envio
        boolean leida
    }
    USUARIO {
        bigint id PK
        varchar nombre
        varchar email UK
        varchar password
        varchar rol
        boolean activo
        bigint socio_id FK,UK
        bigint instructor_id FK,UK
    }
```

| Tabla | Qué guarda | Se relaciona con |
|---|---|---|
| `socio` | Personas inscritas en el centro | `membresia`, `reserva_clase`, `notificacion`, `usuario` |
| `plan` | Catálogo de planes (precio y duración) | `membresia` |
| `membresia` | Plan contratado por un socio y su estado | `socio`, `plan`, `historial_membresia` |
| `historial_membresia` | Auditoría de cada cambio de estado de una membresía | `membresia` |
| `instructor` | Instructores y su especialidad | `horario_clase`, `usuario` |
| `clase` | Tipos de clase y su cupo máximo | `horario_clase` |
| `horario_clase` | Una clase en una fecha y hora con un instructor | `clase`, `instructor`, `reserva_clase` |
| `reserva_clase` | Reserva de un socio en un horario (incluye cancelación) | `socio`, `horario_clase`, `asistencia` |
| `asistencia` | Registro de asistencia de una reserva (máximo una por reserva) | `reserva_clase` |
| `notificacion` | Mensajes enviados a un socio | `socio` |
| `usuario` | Cuenta de acceso con rol; puede ser el perfil de un socio o de un instructor | `socio`, `instructor` |

- Las claves foráneas viven en las tablas hijas (por ejemplo `membresia.socio_id` o `reserva_clase.horario_clase_id`).
- `PK` = clave primaria, `FK` = clave foránea, `UK` = valor único.

## 11. Regla de trabajo

Cada cambio importante debe ser comprensible, trazable y defendible. El repositorio es la fuente de verdad del proyecto.

- Commits claros que describan el cambio realizado.
- No subir contraseñas reales, tokens, archivos `.env` con secretos ni `node_modules/`. La contraseña `12345` y el secreto JWT por defecto son **sólo para desarrollo local**.
- Antes de `git add .`, verificar que el `.gitignore` esté correctamente configurado.
- Los cambios de base de datos se hacen con una **nueva migración Flyway** (`V7__...sql`), nunca editando una migración ya aplicada.

## 12. Documentación

- `docs/01-vision/vision-v0.1.md`: visión, problema, objetivos y alcance.
- `Pasos y guías/`: guías del equipo (Git, GitHub, IntelliJ, DataGrip, Postman, Swagger, arquitectura hexagonal, defensa individual).
- `Laboratorios/Mapas Conceptuales/`: mapas conceptuales por bloque temático.
- `Proyecto Final/fitclub-mobile/README_V3.md` y `ENTREGA_FINAL.md`: detalles de la app móvil.
- Documentación del equipo en Notion:
  - [Documentación oficial en Notion](https://app.notion.com/p/3e68c96c494981ffa550ea4e3c061821)
  - [Tablero de proyecto en Notion](https://app.notion.com/p/e460159e6acb44ac98182893bc991c69)

## Integrantes del equipo

- Javier Caye
- Cristhian Arze
- Ricardo Mendoza
- Leonardo Aguilera
- Joshua Villagomez
- Joseline Zarza
