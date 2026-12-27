# HoneyFlower

**Language:** [English](#english) | [Español](#español)

[![CI](https://github.com/NoemiPuerto/Honey_Flower/actions/workflows/ci.yml/badge.svg)](https://github.com/NoemiPuerto/Honey_Flower/actions/workflows/ci.yml)

## English

An offline-first hybrid mobile application for building hydration and sunscreen habits. HoneyFlower
turns weekly consistency into a garden: each completed cycle can add a living plant, while missed
cycles remain visible in the history of withered plants.

The application works locally without an internet connection and synchronizes changes from authenticated
accounts with Supabase when connectivity is restored. The current application version is
**0.8.0-avance3**. The regular Android package uses the identifier `com.honeyflower.app`; the
MobileNet test variant uses `com.honeyflower.app.mobilenettest`.

### Features

- Onboarding to configure a name, initial plant species, goals, schedules, notifications, and time zone.
- Registration, email confirmation, sign-in, password recovery, and sign-out.
- Water tracking with quick amounts, a custom amount, and temporary camera capture, including experimental
  MobileNet/ONNX visual classification and manual confirmation.
- Sunscreen tracking by scheduled appointments, with 60-minute windows and a single confirmation per appointment.
- Daily history with filters, editing, deletion, and undo for confirmed operations.
- Home screen with water and sunscreen progress, streak, operational calendar, and current plant status.
- Monthly analysis with gardens of living and withered plants, along with cycle progress.
- Profile with statistics, goals, schedules, notification preferences, and synchronization status.
- Scheduled local notifications on Android and controlled simulation in the web environment.
- Guest access with exclusively local data or account access with remote synchronization.

### Architecture

HoneyFlower follows an offline-first architecture. The interface never depends on a remote response
to confirm a local action: it first writes to device storage and then sends the pending operation to
the server.

```mermaid
flowchart LR
    UI[Ionic React] --> DOMAIN[Rules and use cases]
    DOMAIN --> REPO[Local repository]
    REPO --> SQLITE[(SQLite on Android)]
    REPO --> WEB[(Web storage)]
    SQLITE --> OUTBOX[Sync outbox]
    NETWORK[Capacitor Network] --> ENGINE[Sync engine]
    OUTBOX --> ENGINE
    ENGINE --> API[Supabase Data API]
    API --> DB[(PostgreSQL + RLS)]
    DB --> SNAPSHOT[Canonical snapshot]
    SNAPSHOT --> ENGINE
    ENGINE --> SQLITE
    UI --> NATIVE[Capacitor camera and notifications]
```

#### Local persistence

- Android uses `@capacitor-community/sqlite` with a separate database for guests and each authenticated UUID.
- Local migrations are transactional, enable foreign keys, and use WAL.
- Each account mutation is committed together with its outbox entry in the same transaction.
- The browser uses a web storage adapter for development, Storybook, and testing.
- Temporary attempts, receipts, and preferences are validated before replacing confirmed data.

#### Remote synchronization

- `@capacitor/network` detects disconnections and retries when connectivity is restored.
- Operations retain a stable `operation_id` for idempotent retries.
- Supabase Auth supplies the session and JWT used by Row Level Security.
- The Data API receives pending operations; PostgreSQL validates and updates the canonical projection.
- Cursor-based downloads reconstruct SQLite only when no additional local write has occurred.
- Rejections and conflicts retain an audit receipt and generate a review visible in the app.
- Guest data, local paths, and camera files are not synchronized.

### Technology stack

| Area                   | Technologies                                                               |
| ---------------------- | -------------------------------------------------------------------------- |
| Application            | React 19, Ionic React 9, React Router 7, TypeScript 5                      |
| Build                  | Vite 8, npm workspaces                                                     |
| Android                | Capacitor 8, Java 21, Android SDK 36, ONNX Runtime                         |
| Persistence            | Native SQLite, web storage, and transactional repositories                 |
| Backend                | Supabase Auth, Data API, PostgreSQL, SQL functions, and Row Level Security |
| Design                 | Storybook 10, shared tokens, Plus Jakarta Sans, and Figma assets           |
| Testing                | Node Test Runner, Vitest Browser, Playwright, and Storybook Accessibility  |
| Continuous integration | GitHub Actions                                                             |

### Requirements

#### Web development

- Git.
- Node.js **24.13.0**; the version is pinned in `.nvmrc`.
- npm **11**.
- Chromium for running Storybook tests.

#### Android development

- Android Studio with Java 21, or a compatible JDK 21.
- Android SDK 36 and Android Build Tools.
- Windows PowerShell for the automated APK build script.

The application declares `minSdkVersion 24`, equivalent to Android 7.0 or later.

### Installation

```sh
git clone https://github.com/NoemiPuerto/Honey_Flower.git
cd Honey_Flower
npm ci
```

Create the local configuration from the example:

```powershell
Copy-Item apps/mobile/.env.example apps/mobile/.env.local
```

On macOS or Linux:

```sh
cp apps/mobile/.env.example apps/mobile/.env.local
```

The `.env.local` file is ignored by Git.

### Environment variables

Account connectivity and synchronization require two variables in `apps/mobile/.env.local`:

```dotenv
VITE_SUPABASE_URL=https://<project-ref>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_<public-key>
```

| Variable                        | Purpose                                               |
| ------------------------------- | ----------------------------------------------------- |
| `VITE_SUPABASE_URL`             | Public URL of the Supabase project.                   |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Public key for Auth and the Data API from the client. |

Only a `sb_publishable_...` key should be used. Secret keys, `service_role` keys, database passwords,
and connection strings do not belong in the client or repository.

Without these variables, the application can run in local mode, but registration, sign-in, and remote
synchronization remain disabled.

#### Authentication redirects

The Supabase project must allow the destinations used by the application:

```text
http://127.0.0.1:5173/cuenta/callback
http://127.0.0.1:5173/cuenta/callback?flow=recovery
honeyflower://auth/callback
honeyflower://auth/callback?flow=recovery
```

If development uses `localhost` instead of `127.0.0.1`, that origin must be registered separately.
Confirmation and recovery links use PKCE and must be opened on the same device where the request
was initiated.

### Running locally

Start the web application:

```sh
npm run dev
```

The application is available at <http://127.0.0.1:5173>.

Start the component catalog:

```sh
npm run storybook
```

Storybook is available at <http://127.0.0.1:6006>.

To review a production build:

```sh
npm run build
npm run preview
```

### Supabase

The remote schema is versioned in `supabase/migrations` and must be applied in chronological order:

1. `create_sync_foundation`: creates profiles, preferences, cycles, goals, schedules, records,
   operations, checkpoints, and devices.
2. `process_sync_operations`: validates the outbox and updates the canonical projection in a transaction.
3. `pull_sync_snapshot`: exposes an authenticated, RLS-restricted read to reconstruct SQLite.
4. `align_offline_cycle_history`: validates local cycle openings when synchronizing after an absence,
   without modifying historical operations.

Public tables have RLS enabled. Canonical projections are read-only for the app; the client can
insert pending operations and manage only the cursor of its own installations. The remote processor
cannot be invoked directly by the authenticated role.

The synchronization SQL tests are in `supabase/tests/process_sync_operations.sql` and run within a
transaction with `ROLLBACK`, so they do not retain fixtures.

### Postman collection

The exported collection is located at:

```text
postman/HoneyFlower-Avance3.postman_collection.json
```

It includes authentication, RLS validation, `GET`, `POST`, `PUT`, and `DELETE` operations on a temporary
installation, receipt queries, and canonical snapshot downloads. The `DELETE` request removes the
temporary installation and the subsequent `GET` confirms its cleanup.

After importing it into Postman, fill in these collection variables:

- `publishable_key`
- `test_email`
- `test_password`

The Supabase URL can be replaced using `supabase_url`. Tokens and the user UUID are obtained at runtime
and are not included in the file.

Validate the collection structure without making external requests:

```sh
npm run test:postman
```

#### Phase 3 validation

1. Import the collection into Postman and use a test account with a confirmed email address.
2. Fill in the connection variables locally, without publishing credentials or tokens.
3. Run the ten requests in order with Collection Runner or individually using Send; verify their assertions.
4. Save a screenshot of the summary, concealing tokens, passwords, and personal identifiers.
5. On Android, sign in, record a habit in airplane mode, and restart the app while offline.
6. Verify that the record persists, reconnect, and confirm that it appears only once in Supabase.
7. Save screenshots of the local, pending, and synchronized states; document the device, version, and date.

Structural validation with `npm run test:postman` and automated tests do not replace running the
collection against Supabase or testing on a physical Android device. Do not record results as passed
until there is evidence of their execution.

#### Technical closeout results (November 29, 2026)

- [Evidence, requirements matrix, and demonstration script](docs/fase-3/cierre-avance3.md).
- [Cycle correction report](docs/fase-3/reporte-sincronizacion-offline.md).
- [CI for the validated code](https://github.com/Tubiruchi/Honey_Flower/actions/runs/46303778205):
  215 Node tests and 439 Storybook tests passed; builds succeeded.
- Debug APK installed on a physical Android device; 500 ml were recorded offline, retained after the
  app was closed and reopened, and synchronized upon reconnection without duplicates.
- All ten Postman HTTP requests returned the expected bodies. They were run individually; a Runner
  summary was not retained and not all assertions were visually verified.
- The cycle transition after a prolonged absence is covered by local and SQL regression tests;
  reproduction on a physical device and multi-device testing remain pending.

The original `v0.8.0-avance3` tag identifies the historical submission; subsequent corrections and
evidence are in the integration history. The closeout is documented with its actual date, not the
activity's deadline.

### Testing and quality

Install Chromium once before running the visual tests:

```sh
npm exec --workspace @honeyflower/mobile -- playwright install chromium
```

| Command                   | Verification                                                        |
| ------------------------- | ------------------------------------------------------------------- |
| `npm run check`           | Tokens, ESLint, TypeScript, and formatting.                         |
| `npm run test:onboarding` | Onboarding rules and navigation.                                    |
| `npm run test:local`      | Domain, SQLite, camera, notices, repositories, and synchronization. |
| `npm run test:postman`    | Collection structure, methods, and credential protection.           |
| `npm run test-storybook`  | Stories, interactions, and accessibility in Chromium.               |
| `npm test`                | Complete test suite.                                                |
| `npm run build`           | Production build of the application.                                |
| `npm run build-storybook` | Static Storybook catalog.                                           |

Generated results are written to `apps/mobile/dist` and `apps/mobile/storybook-static`; both directories
are ignored by Git.

### Android

The [Android beta](https://github.com/NoemiPuerto/Honey_Flower/releases/tag/v0.8.0-avance3-mobilenettest)
can be downloaded directly from GitHub Releases. It includes the ONNX model and an SHA-256 file to
verify integrity. This is a debug-signed test build and runs in local mode; sign-in and remote
synchronization are not configured in this beta.

Synchronize web assets and plugins with the native project:

```sh
npm run android:sync
```

Open the project in Android Studio:

```sh
npm run android:open
```

On Windows, generate a test APK from the repository root:

```sh
npm run apk:build
```

The script builds the web application, synchronizes Capacitor, runs Gradle, verifies the debug
signature, and creates the APK along with its SHA-256 in `artifacts/android`.

To temporarily share the APK with a phone on the same local network:

```sh
npm run apk:serve
```

The server prints the local download address and exposes only the APK and its icon. This build is
intended for testing; it is not a substitute for a signed store release build.

### Repository structure

```text
.
├── .github/workflows/       Continuous integration
├── apps/mobile/
│   ├── android/             Native Capacitor project
│   ├── src/
│   │   ├── app/             Startup, routing, and global providers
│   │   ├── assets/          Versioned visual assets
│   │   ├── features/        Features organized by domain
│   │   ├── shared/
│   │   │   ├── components/  Reusable components and their stories
│   │   │   ├── data/        Repositories, SQLite, and synchronization
│   │   │   ├── native/      Camera, network, and notification adapters
│   │   │   └── styles/      Shared styles
│   │   └── stories/         Storybook documentation and compositions
│   └── tests/               Domain and local integration tests
├── packages/
│   ├── contracts/           Shared TypeScript contracts
│   └── design-tokens/       Source tokens and generated CSS
├── postman/                 Exported REST collection
├── scripts/                 Build, validation, and utilities
└── supabase/
    ├── migrations/          Versioned PostgreSQL schema
    └── tests/               Transactional backend tests
```

### Security and privacy

- Remote authorization depends on the Supabase Auth JWT and RLS policies based on `auth.uid()`.
- Private keys and database credentials are never included in the mobile bundle.
- Canonical tables do not accept direct writes from the client.
- Remote operations are idempotent and validated before modifying the user's projection.
- Each account maintains an isolated SQLite database; signing out does not mix data with another account.
- Camera photographs are temporary and are not sent to Supabase.
- Public error messages avoid exposing technical responses, tokens, or credentials.

### Continuous integration

GitHub Actions runs on every pull request and each change to `main`:

1. Reproducible dependency installation with `npm ci`.
2. Code, token, type, and format validation.
3. Complete test suite with Chromium.
4. Application and Storybook builds.
5. Temporary publication of the static catalog as a workflow artifact.

The `android-beta-release.yml` workflow builds and verifies the test APK, checks the ONNX model, and
publishes the beta version and its SHA-256 to GitHub Releases.

### Current limitations

- Water capture incorporates experimental MobileNet/ONNX visual recognition, preview, and manual
  confirmation. Model accuracy and its performance across Android devices require additional
  physical validation; visual detection does not confirm ingestion.
- The APK generated by the script is a debug build intended for internal testing.
- Synchronization across multiple devices requires additional validation on physical phones.
- TalkBack, flashlight signaling, and Android manufacturer-specific behavior are reviewed separately
  from automated browser tests.

### Maintainer

Project maintained by [Pedro Ortegón (`Tubiruchi`)](https://github.com/Tubiruchi).

---

## Español

Aplicación móvil híbrida y offline-first para construir hábitos de hidratación y uso de protector
solar. HoneyFlower convierte la constancia semanal en un jardín: cada ciclo completado puede sumar
una planta viva, mientras que los ciclos no alcanzados permanecen disponibles en el historial de
plantas marchitas.

La aplicación funciona localmente sin conexión y sincroniza los cambios de cuentas autenticadas con
Supabase cuando la red vuelve a estar disponible. La versión actual de la aplicación es
**0.8.0-avance3**. El paquete Android regular usa el identificador `com.honeyflower.app`; la
variante de prueba con MobileNet usa `com.honeyflower.app.mobilenettest`.

### Funcionalidad

- Onboarding para configurar nombre, especie inicial, metas, horarios, notificaciones y zona horaria.
- Registro, confirmación de correo, inicio de sesión, recuperación de contraseña y cierre de sesión.
- Registro de agua mediante cantidades rápidas, cantidad personalizada y captura temporal con cámara,
  con clasificación visual experimental mediante MobileNet/ONNX y confirmación manual.
- Registro de protector solar por citas, con ventanas de 60 minutos y una sola confirmación por cita.
- Historial diario con filtros, edición, eliminación y deshacer sobre operaciones confirmadas.
- Inicio con progreso de agua, protector, racha, calendario operativo y estado actual de la planta.
- Análisis por mes con jardines de plantas vivas y marchitas, además del progreso del ciclo.
- Perfil con estadísticas, metas, horarios, preferencias de notificación y estado de sincronización.
- Notificaciones locales programadas en Android y simulación controlada en el entorno web.
- Uso como invitado con datos exclusivamente locales o como cuenta con sincronización remota.

### Arquitectura

HoneyFlower usa una arquitectura offline-first. La interfaz nunca depende de una respuesta remota para
confirmar una acción local: primero escribe en el almacenamiento del dispositivo y después entrega la
operación pendiente al servidor.

```mermaid
flowchart LR
    UI[Ionic React] --> DOMAIN[Reglas y casos de uso]
    DOMAIN --> REPO[Repositorio local]
    REPO --> SQLITE[(SQLite en Android)]
    REPO --> WEB[(Almacenamiento web)]
    SQLITE --> OUTBOX[Outbox de sincronización]
    NETWORK[Capacitor Network] --> ENGINE[Motor de sincronización]
    OUTBOX --> ENGINE
    ENGINE --> API[Supabase Data API]
    API --> DB[(PostgreSQL + RLS)]
    DB --> SNAPSHOT[Snapshot canónico]
    SNAPSHOT --> ENGINE
    ENGINE --> SQLITE
    UI --> NATIVE[Cámara y notificaciones Capacitor]
```

#### Persistencia local

- Android usa `@capacitor-community/sqlite` con una base independiente para invitado y para cada UUID
  autenticado.
- Las migraciones locales son transaccionales, activan llaves foráneas y utilizan WAL.
- Cada mutación de una cuenta se confirma junto con su entrada de outbox en la misma transacción.
- El navegador utiliza un adaptador de almacenamiento web para desarrollo, Storybook y pruebas.
- Los intentos temporales, recibos y preferencias se validan antes de sustituir datos confirmados.

#### Sincronización remota

- `@capacitor/network` detecta desconexiones y reintenta al recuperar conectividad.
- Las operaciones mantienen un `operation_id` estable para permitir reintentos idempotentes.
- Supabase Auth proporciona la sesión y el JWT usado por Row Level Security.
- La Data API recibe operaciones pendientes; PostgreSQL valida y actualiza la proyección canónica.
- La descarga por cursor reconstruye SQLite únicamente cuando no apareció otra escritura local.
- Rechazos y conflictos conservan un recibo de auditoría y generan una revisión visible en la app.
- Invitados, rutas locales y archivos de cámara no se sincronizan.

### Tecnologías

| Área                 | Tecnologías                                                                |
| -------------------- | -------------------------------------------------------------------------- |
| Aplicación           | React 19, Ionic React 9, React Router 7, TypeScript 5                      |
| Compilación          | Vite 8, npm workspaces                                                     |
| Android              | Capacitor 8, Java 21, Android SDK 36, ONNX Runtime                         |
| Persistencia         | SQLite nativo, almacenamiento web y repositorios transaccionales           |
| Backend              | Supabase Auth, Data API, PostgreSQL, funciones SQL y Row Level Security    |
| Diseño               | Storybook 10, tokens compartidos, Plus Jakarta Sans y recursos desde Figma |
| Pruebas              | Node Test Runner, Vitest Browser, Playwright y Storybook Accessibility     |
| Integración continua | GitHub Actions                                                             |

### Requisitos

#### Desarrollo web

- Git.
- Node.js **24.13.0**; la versión está fijada en `.nvmrc`.
- npm **11**.
- Chromium para ejecutar las pruebas de Storybook.

#### Desarrollo Android

- Android Studio con Java 21, o un JDK 21 compatible.
- Android SDK 36 y Android Build Tools.
- Windows PowerShell para el script automatizado de construcción de la APK.

La aplicación declara `minSdkVersion 24`, equivalente a Android 7.0 o posterior.

### Instalación

```sh
git clone https://github.com/NoemiPuerto/Honey_Flower.git
cd Honey_Flower
npm ci
```

Crear la configuración local a partir del ejemplo:

```powershell
Copy-Item apps/mobile/.env.example apps/mobile/.env.local
```

En macOS o Linux:

```sh
cp apps/mobile/.env.example apps/mobile/.env.local
```

El archivo `.env.local` está ignorado por Git.

### Variables de entorno

La conexión de cuentas y sincronización requiere dos variables en `apps/mobile/.env.local`:

```dotenv
VITE_SUPABASE_URL=https://<project-ref>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_<clave-publica>
```

| Variable                        | Uso                                                  |
| ------------------------------- | ---------------------------------------------------- |
| `VITE_SUPABASE_URL`             | URL pública del proyecto Supabase.                   |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Clave pública para Auth y Data API desde el cliente. |

Solo debe utilizarse una clave `sb_publishable_...`. Las claves secretas, `service_role`, contraseñas
de base de datos y cadenas de conexión no pertenecen al cliente ni al repositorio.

Sin estas variables, la aplicación puede ejecutarse en modo local, pero el registro, el inicio de
sesión y la sincronización remota permanecen deshabilitados.

#### Redirecciones de autenticación

El proyecto Supabase debe permitir los destinos utilizados por la aplicación:

```text
http://127.0.0.1:5173/cuenta/callback
http://127.0.0.1:5173/cuenta/callback?flow=recovery
honeyflower://auth/callback
honeyflower://auth/callback?flow=recovery
```

Si se desarrolla con `localhost` en lugar de `127.0.0.1`, ese origen debe registrarse por separado.
Los enlaces de confirmación y recuperación usan PKCE y deben abrirse en el mismo dispositivo donde se
inició la solicitud.

### Ejecución local

Iniciar la aplicación web:

```sh
npm run dev
```

La aplicación queda disponible en <http://127.0.0.1:5173>.

Iniciar el catálogo de componentes:

```sh
npm run storybook
```

Storybook queda disponible en <http://127.0.0.1:6006>.

Para revisar una compilación de producción:

```sh
npm run build
npm run preview
```

### Supabase

El esquema remoto está versionado en `supabase/migrations` y debe aplicarse en orden cronológico:

1. `create_sync_foundation`: crea perfiles, preferencias, ciclos, metas, horarios, registros,
   operaciones, checkpoints y dispositivos.
2. `process_sync_operations`: valida la outbox y actualiza la proyección canónica en una transacción.
3. `pull_sync_snapshot`: expone una lectura autenticada y limitada por RLS para reconstruir SQLite.
4. `align_offline_cycle_history`: valida las aperturas locales de ciclos al sincronizar después de
   una ausencia, sin modificar operaciones históricas.

Las tablas públicas tienen RLS habilitado. Las proyecciones canónicas son de solo lectura para la app;
el cliente puede insertar operaciones pendientes y administrar únicamente el cursor de sus propias
instalaciones. El procesador remoto no puede invocarse directamente desde el rol autenticado.

Las pruebas SQL de sincronización están en `supabase/tests/process_sync_operations.sql` y se ejecutan
dentro de una transacción con `ROLLBACK`, por lo que no conservan fixtures.

### Colección Postman

La colección exportada está en:

```text
postman/HoneyFlower-Avance3.postman_collection.json
```

Incluye autenticación, validación de RLS, operaciones `GET`, `POST`, `PUT` y `DELETE` sobre una
instalación temporal, consulta de recibos y descarga del snapshot canónico. La petición `DELETE`
elimina la instalación temporal y el `GET` siguiente confirma su limpieza.

Después de importarla en Postman, completar estas variables de la colección:

- `publishable_key`
- `test_email`
- `test_password`

El URL de Supabase puede sustituirse mediante `supabase_url`. Los tokens y el UUID del usuario se
obtienen en tiempo de ejecución y no están incluidos en el archivo.

Validar la estructura de la colección sin realizar peticiones externas:

```sh
npm run test:postman
```

#### Validación de la fase 3

1. Importar la colección en Postman y usar una cuenta de prueba con correo confirmado.
2. Completar las variables de conexión de forma local, sin publicar credenciales ni tokens.
3. Ejecutar las diez peticiones en orden con Collection Runner o individualmente con Send;
   comprobar sus aserciones.
4. Guardar una captura del resumen, ocultando tokens, contraseñas e identificadores personales.
5. En Android, iniciar sesión, registrar un hábito en modo avión y reiniciar la app sin conexión.
6. Comprobar que el registro persiste, reconectar y verificar que aparece una sola vez en Supabase.
7. Guardar capturas del estado local, pendiente y sincronizado; documentar dispositivo, versión y fecha.

La validación estructural con `npm run test:postman` y las pruebas automatizadas no sustituyen
la ejecución de la colección contra Supabase ni la prueba física de Android. No registrar
resultados como aprobados hasta contar con evidencia de su ejecución.

#### Resultados del cierre técnico (29 de noviembre de 2026)

- [Evidencias, matriz de requisitos y guion de demostración](docs/fase-3/cierre-avance3.md).
- [Reporte de corrección de ciclos](docs/fase-3/reporte-sincronizacion-offline.md).
- [CI del código validado](https://github.com/Tubiruchi/Honey_Flower/actions/runs/46303778205):
  215 pruebas de Node y 439 de Storybook aprobadas; compilaciones correctas.
- APK de depuración instalada en Android físico; 500 ml registrados sin red, conservados tras
  cerrar y reabrir la app, y sincronizados al reconectar sin duplicados.
- Las diez peticiones HTTP de Postman devolvieron los cuerpos esperados. Se ejecutaron de forma
  individual; no se conserva un resumen de Runner ni se verificaron visualmente todas las aserciones.
- La transición de ciclos tras ausencia prolongada está cubierta por regresiones locales y SQL;
  su reproducción física y la prueba multidispositivo permanecen pendientes.

El tag original `v0.8.0-avance3` identifica la entrega histórica; las correcciones y evidencias
posteriores están en el historial de integración. El cierre se documenta con su fecha real, no con
la fecha límite de la actividad.

### Pruebas y calidad

Instalar Chromium una vez antes de ejecutar las pruebas visuales:

```sh
npm exec --workspace @honeyflower/mobile -- playwright install chromium
```

| Comando                   | Verificación                                                      |
| ------------------------- | ----------------------------------------------------------------- |
| `npm run check`           | Tokens, ESLint, TypeScript y formato.                             |
| `npm run test:onboarding` | Reglas y navegación del onboarding.                               |
| `npm run test:local`      | Dominio, SQLite, cámara, avisos, repositorios y sincronización.   |
| `npm run test:postman`    | Estructura, métodos y protección de credenciales de la colección. |
| `npm run test-storybook`  | Historias, interacciones y accesibilidad en Chromium.             |
| `npm test`                | Suite completa de pruebas.                                        |
| `npm run build`           | Compilación de producción de la aplicación.                       |
| `npm run build-storybook` | Catálogo estático de Storybook.                                   |

Los resultados generados se escriben en `apps/mobile/dist` y `apps/mobile/storybook-static`; ambos
directorios están ignorados por Git.

### Android

La [beta de Android](https://github.com/NoemiPuerto/Honey_Flower/releases/tag/v0.8.0-avance3-mobilenettest)
se puede descargar directamente desde GitHub Releases. Incluye el modelo ONNX y un archivo SHA-256
para verificar la integridad. Es una compilación de prueba con firma de depuración y funciona en modo
local; el inicio de sesión y la sincronización remota no están configurados en esta beta.

Sincronizar los recursos web y plugins con el proyecto nativo:

```sh
npm run android:sync
```

Abrir el proyecto en Android Studio:

```sh
npm run android:open
```

En Windows, generar una APK de prueba desde la raíz del repositorio:

```sh
npm run apk:build
```

El script compila la aplicación web, sincroniza Capacitor, ejecuta Gradle, verifica la firma de depuración
y crea el APK junto con su SHA-256 en `artifacts/android`.

Para compartir temporalmente la APK con un teléfono en la misma red local:

```sh
npm run apk:serve
```

El servidor imprime la dirección local de descarga y solo expone la APK y su icono. Esta construcción es
para pruebas; no sustituye una compilación de publicación firmada para una tienda.

### Estructura del repositorio

```text
.
├── .github/workflows/       Integración continua
├── apps/mobile/
│   ├── android/             Proyecto nativo Capacitor
│   ├── src/
│   │   ├── app/             Arranque, rutas y proveedores globales
│   │   ├── assets/          Recursos visuales versionados
│   │   ├── features/        Funcionalidades organizadas por dominio
│   │   ├── shared/
│   │   │   ├── components/  Componentes reutilizables y sus historias
│   │   │   ├── data/        Repositorios, SQLite y sincronización
│   │   │   ├── native/      Adaptadores de cámara, red y notificaciones
│   │   │   └── styles/      Estilos compartidos
│   │   └── stories/         Documentación y composiciones de Storybook
│   └── tests/               Pruebas de dominio e integración local
├── packages/
│   ├── contracts/           Contratos TypeScript compartidos
│   └── design-tokens/       Tokens fuente y CSS generado
├── postman/                 Colección REST exportada
├── scripts/                 Construcción, validación y utilidades
└── supabase/
    ├── migrations/          Esquema PostgreSQL versionado
    └── tests/               Pruebas transaccionales del backend
```

### Seguridad y privacidad

- La autorización remota depende del JWT de Supabase Auth y políticas RLS basadas en `auth.uid()`.
- Las claves privadas y credenciales de base de datos nunca se incluyen en el bundle móvil.
- Las tablas canónicas no aceptan escrituras directas del cliente.
- Las operaciones remotas son idempotentes y se validan antes de modificar la proyección del usuario.
- Cada cuenta mantiene una base SQLite aislada; cerrar sesión no mezcla datos con otra cuenta.
- Las fotografías de cámara son temporales y no se envían a Supabase.
- Los mensajes públicos de error evitan exponer respuestas técnicas, tokens o credenciales.

### Integración continua

GitHub Actions ejecuta en cada pull request y en cada cambio de `main`:

1. Instalación reproducible mediante `npm ci`.
2. Validación de código, tokens, tipos y formato.
3. Suite completa de pruebas con Chromium.
4. Compilación de la aplicación y Storybook.
5. Publicación temporal del catálogo estático como artefacto del workflow.

El workflow `android-beta-release.yml` compila y verifica el APK de prueba, comprueba el modelo ONNX
y publica la versión beta y su SHA-256 en GitHub Releases.

### Limitaciones actuales

- La captura de agua integra reconocimiento visual experimental con MobileNet/ONNX, vista previa y
  confirmación manual. La precisión del modelo y su funcionamiento en diversos dispositivos Android
  requieren validación física adicional; la detección visual no confirma la ingestión.
- La APK generada por el script es una construcción de depuración destinada a pruebas internas.
- La sincronización entre múltiples dispositivos requiere validación adicional en teléfonos físicos.
- Las revisiones con TalkBack, señal de linterna y comportamiento específico de fabricantes Android se
  realizan por separado de las pruebas automatizadas del navegador.

### Responsable

Proyecto mantenido por [Pedro Ortegón (`Tubiruchi`)](https://github.com/Tubiruchi).
