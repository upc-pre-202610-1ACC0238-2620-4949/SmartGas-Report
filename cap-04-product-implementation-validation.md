# Capítulo IV: Product Implementation & Validation

En este capítulo se explica y evidencia el proceso de implementación, pruebas, documentación, despliegue y validación de los productos de SmartGas: el landing page, los web services RESTful y la aplicación móvil nativa para Android. Conforme al sílabo, el TB1 evalúa el desarrollo nativo; la aplicación cross-platform en Flutter se incorporará a partir del Sprint 3. El capítulo comprende la gestión de la configuración del software y el Sprint 1.

## 4.1. Software Configuration Management

En esta sección se establecen las herramientas, las convenciones y los procedimientos que permiten mantener la consistencia de los productos de SmartGas durante su ciclo de vida.

### 4.1.1. Software Development Environment Configuration

| Actividad | Producto | Propósito en el proyecto | Ruta de referencia o descarga |
|:--|:--|:--|:--|
| Project Management | Trello | Product Backlog y Sprint Backlog con el estado de cada tarea. | https://trello.com |
| Project Management | Discord y WhatsApp | Reuniones de Sprint Planning, Review y Retrospective, y coordinación diaria. | https://discord.com |
| Requirements Management | UXPressia | User Personas, Journey Maps, Empathy Maps e Impact Maps. | https://uxpressia.com |
| Requirements Management | Miro | EventStorming, Candidate Context Discovery y Bounded Context Canvases. | https://miro.com |
| Product UX/UI Design | Figma | Wireframes, mock-ups y prototipo navegable de la app y del landing page. | https://www.figma.com |
| Product UX/UI Design | LucidChart | Wireflows y user flows. | https://lucid.app |
| Software Design | Structurizr | Modelo C4 (`diagrams/workspace.dsl`). | https://structurizr.com |
| Software Design | PlantUML (C4-PlantUML) | Diagramas C4, de clases y de base de datos como código (`diagrams/*.puml`). | https://plantuml.com |
| Software Development | Android Studio | IDE de la app nativa (Kotlin 2, Jetpack Compose, Material 3, Gemini in Android Studio para sugerencias de código). | https://developer.android.com/studio |
| Software Development | JetBrains Rider / Visual Studio Code | IDE de los web services en C# y del landing page. | https://www.jetbrains.com/rider · https://code.visualstudio.com |
| Software Development | .NET SDK 10 | Compilación y ejecución de los web services en ASP.NET Core. | https://dotnet.microsoft.com/download |
| Software Development | Flutter SDK y Dart | App cross-platform (Sprints 3 y 4). | https://docs.flutter.dev/get-started/install |
| Software Development | Docker Desktop | Base de datos PostgreSQL local y construcción de la imagen de los web services. | https://www.docker.com/products/docker-desktop |
| Software Development | Postman | Pruebas manuales de los endpoints. | https://www.postman.com |
| Software Testing | JUnit 4, MockK y Compose UI Test | Pruebas unitarias e instrumentadas de la app Android. | https://developer.android.com/training/testing |
| Software Testing | xUnit y Reqnroll | Pruebas unitarias y de aceptación (Gherkin) de los web services. | https://xunit.net · https://reqnroll.net |
| Software Deployment | Netlify | Hosting del landing page. | https://www.netlify.com |
| Software Deployment | Render | Contenedor Docker de los web services y base de datos PostgreSQL administrada. | https://render.com |
| Software Deployment | Firebase (Cloud Messaging y App Distribution) | Notificaciones push y distribución de versiones de prueba de la app. | https://console.firebase.google.com |
| Software Documentation | Swagger UI (Swashbuckle) | Documentación OpenAPI de los web services. | https://smartgas-api-abop.onrender.com/swagger |
| Software Documentation | GitHub y Markdown | Informe del proyecto y README de cada repositorio. | https://github.com |

### 4.1.2. Source Code Management

El equipo utiliza GitHub como plataforma de control de versiones dentro de la organización del curso. Los productos desarrollados en Aplicaciones Web se migran a esta organización para conservar su historial y continuar su evolución.

**Organización:** https://github.com/upc-pre-202610-1ACC0238-2620-4949

| Producto | Repositorio |
|:--|:--|
| Informe del proyecto | https://github.com/upc-pre-202610-1ACC0238-2620-4949/SmartGas-Report |
| Landing Page | https://github.com/upc-pre-202610-1ACC0238-2620-4949/Landing-Page |
| Web Services | https://github.com/upc-pre-202610-1ACC0238-2620-4949/Backend |
| App Android (nativa) | https://github.com/upc-pre-202610-1ACC0238-2620-4949/Frontend |
| App Flutter (cross-platform, Sprint 3) | Se creará al inicio del Sprint 3. |

**GitFlow.** Se aplica el modelo *A successful Git branching model* de Vincent Driessen en todos los repositorios:

| Rama | Propósito | Convención de nombre | Ejemplo |
|:--|:--|:--|:--|
| main | Versión estable y desplegada de cada entrega. | `main` | — |
| develop | Integración de los features terminados. | `develop` | — |
| Feature | Desarrollo de una User Story, Technical Story o Spike. Nace de develop y vuelve a develop mediante pull request revisado por otro integrante. | `feature/<id>-<descripcion-corta>` | `feature/us07-overall-status`, `feature/ts11-fcm-push`, `spike/sp01-mlkit-qr` |
| Release | Preparación de una entrega (AV1, TB1, AV2, TB2). Nace de develop y se fusiona en main y develop. | `release/<version>` | `release/1.0.0` |
| Hotfix | Corrección urgente sobre main. Se fusiona en main y develop. | `hotfix/<version>` | `hotfix/1.0.1` |

En el repositorio del informe, las ramas de feature corresponden a cada capítulo: `feature/caratula`, `feature/chapter-1`, `feature/chapter-2`, `feature/chapter-3` y `feature/chapter-4`.

**Semantic Versioning 2.0.0.** Las versiones siguen el formato `MAJOR.MINOR.PATCH`. Cada entrega con un sprint cerrado incrementa la versión menor (0.1.0 en el Sprint 1 de la app, 0.2.0 en el Sprint 2), las correcciones incrementan la versión de parche y la versión 1.0.0 se reserva para el TB2. Cada release se marca con un tag (`v0.1.0`) y la app Android usa el mismo valor en `versionName`.

**Conventional Commits.** Cada mensaje sigue el formato `<type>(<scope>): <description>` en inglés y en modo imperativo, con un cuerpo opcional que explica el porqué.

| Tipo | Uso | Ejemplo |
|:--|:--|:--|
| feat | Nueva funcionalidad | `feat(monitoring): add overall status card to home screen` |
| fix | Corrección de un error | `fix(alerts): keep confirmation when device is offline` |
| docs | Documentación | `docs(chapter-4): add sprint 1 planning` |
| style | Formato sin cambio de lógica | `style(landing): align pricing cards` |
| refactor | Reestructuración sin cambio de comportamiento | `refactor(iam): extract session data store` |
| test | Pruebas | `test(detection): add severity rules unit tests` |
| chore | Configuración y dependencias | `chore(android): add retrofit and room dependencies` |
| ci | Integración y despliegue | `ci(api): add render deploy hook` |

### 4.1.3. Source Code Style Guide & Conventions

Todos los elementos del código (clases, métodos, variables, archivos, recursos y endpoints) se nombran en inglés.

**HTML5 y CSS3 (landing page).** Se siguen la *Google HTML/CSS Style Guide* y las *HTML Style Guide and Coding Conventions* de W3Schools: declaración `<!doctype html>`, elementos y atributos en minúsculas, valores de atributos entre comillas dobles, indentación de 2 espacios, atributo `alt` en todas las imágenes, etiquetas semánticas (`header`, `nav`, `section`, `footer`), clases en kebab-case (`.pricing-card`) y sin uso de `!important`.

**JavaScript (landing page).** Se sigue la *Google JavaScript Style Guide*: `const` y `let` en lugar de `var`, camelCase para variables y funciones, punto y coma al final de cada sentencia y funciones pequeñas con un solo propósito.

**C# (web services).** Se siguen las *C# Coding Conventions* de Microsoft y las convenciones de ASP.NET Core: PascalCase para clases, métodos y propiedades; camelCase con prefijo `_` para campos privados (`_zoneService`); sufijo `Async` en métodos asíncronos; un controller por recurso con rutas en plural y kebab-case (`/api/v1/sensor-readings`); DTOs con los sufijos `Request` y `Response`; e inyección de dependencias por constructor.

**Kotlin (app Android).** Se siguen las *Kotlin Coding Conventions*, la *Android Kotlin Style Guide* y las *API Guidelines for Jetpack Compose*: PascalCase para clases y funciones `@Composable` (`OverallStatusCard`), camelCase para funciones y propiedades, UPPER_SNAKE_CASE para constantes, indentación de 4 espacios, un paquete por bounded context (`pe.firesecure.smartgas.monitoring`), estado de UI inmutable expuesto mediante `StateFlow` y parámetro `modifier: Modifier = Modifier` como primer parámetro opcional de cada Composable. Los textos se definen en `strings.xml`, nunca en el código.

**Dart (app Flutter, Sprint 3).** Se seguirá *Effective Dart*: UpperCamelCase para clases, lowerCamelCase para miembros, snake_case para archivos y `dart format` antes de cada commit.

**Gherkin (pruebas de aceptación).** Se siguen las *Gherkin Conventions for Readable Specifications*: un archivo `.feature` por User Story, escritos en inglés, con un `Feature` cuyo nombre coincide con el título de la historia, escenarios declarativos (sin detalles de interfaz), pasos en tercera persona y `Scenario Outline` con `Examples` cuando cambian solo los datos.

### 4.1.4. Software Deployment Configuration

La siguiente configuración permite desplegar cada producto a partir de su repositorio. La distribución física resultante se muestra en el Deployment Diagram de la sección 2.5.3.3.

<div align="center">
  <img alt="SmartGas - Software Architecture Deployment Diagram" src="assets/85-Deployment_Diagram.png" width="600" />
</div>

**Landing Page (Netlify)**

1. El repositorio Landing-Page mantiene en la raíz `index.html`, `styles.css`, `script.js` y la carpeta `images/`.
2. En Netlify se importa el repositorio desde GitHub (*Add new site → Import an existing project*), sin comando de build y con la raíz del repositorio como carpeta de publicación.
3. Cada push a la rama de producción publica automáticamente una nueva versión con HTTPS en https://smartgas-landingpage.netlify.app/.
4. Se verifica el sitio en un navegador de escritorio y en uno móvil, el cambio de idioma y los enlaces de descarga y de términos y condiciones.

**Web Services (Render con Docker)**

1. El repositorio Backend contiene un Dockerfile multietapa: compila con `mcr.microsoft.com/dotnet/sdk:10.0` y ejecuta con `mcr.microsoft.com/dotnet/aspnet:10.0` en el puerto 8080.
2. En Render se crea una base de datos PostgreSQL y un Web Service de tipo Docker conectado a la rama `main`.
3. Se configuran las variables de entorno `ConnectionStrings__DefaultConnection` (cadena de conexión de Render), `ASPNETCORE_ENVIRONMENT=Production` y, a partir del Sprint 2, `FIREBASE_CREDENTIALS_JSON` para el envío de notificaciones push.
4. Al iniciar, la aplicación aplica las migraciones de EF Core y carga los planes con `DatabaseSeeder`.
5. Se verifica el despliegue en `/swagger` y con una solicitud a `GET /api/v1/plans`.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY ["SmartGas.Api.csproj", "./"]
RUN dotnet restore "SmartGas.Api.csproj"
COPY . .
RUN dotnet publish "SmartGas.Api.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "SmartGas.Api.dll"]
```

**App Android (Firebase App Distribution)**

1. Se registra la app `com.smartgas_frontend` en un proyecto de Firebase y se agrega `google-services.json` al módulo `app` (excluido del repositorio público mediante `.gitignore` y compartido por un canal privado).
2. La URL base de los web services se define por build type en `buildConfigField` (`API_BASE_URL`).
3. Se genera un APK firmado de release desde *Build → Generate Signed App Bundle / APK*, con el keystore del equipo guardado fuera del repositorio.
4. En Firebase App Distribution se sube el APK, se agregan los testers del grupo «firesecure-team» y del docente, y se envían las invitaciones.
5. La app se instala en un dispositivo físico desde el enlace de invitación para la demostración.

**App Flutter (Sprints 3 y 4).** Se distribuirá con el mismo proyecto de Firebase, generando el APK con `flutter build apk --release` y, para iOS, mediante TestFlight si se cuenta con una cuenta de Apple Developer.

## 4.2. Landing Page, Services & Applications Implementation

### 4.2.1. Sprint 1

#### 4.2.1.1. Sprint Planning 1

El Sprint 1 inicia el desarrollo móvil de SmartGas. Su planificación tomó como insumos el Product Backlog corregido tras el AV1, el landing page y los web services desarrollados en Aplicaciones Web, y el requisito del TB1: landing page desplegado, web services desplegados al 70 % y pantallas core de la aplicación.

| Sprint # | Sprint 1 |
|:--|:--|
| **Sprint Planning Background** | |
| Date | 2026-09-21 |
| Time | 08:00 PM |
| Location | Reunión virtual en Discord |
| Prepared By | Rioja Nuñez, Franco Diego |
| Attendees (to planning meeting) | Espinar Martínez, Gabriel Ferran / Guevara Serrano, Diego Ismael / Huaman Olivos, Yeira Shari / Rioja Nuñez, Franco Diego / Vivar Cesar, David Ignacio |
| Sprint n – 1 Review Summary | Es el primer sprint del curso. Como antecedente, en el AV1 se presentaron los Capítulos I y II; el docente aprobó la introducción, los User Personas, las Spike Stories, los Bounded Contexts y el C4, y pidió corregir el Problem Statement, las hipótesis, el análisis de entrevistas, los criterios de aceptación y el orden del backlog. |
| Sprint n – 1 Retrospective Summary | El equipo acordó trabajar cada capítulo en su propia rama, revisar los pull requests antes de integrarlos en develop, distribuir el desarrollo móvil entre los cinco integrantes y reunirse dos veces por semana. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | Our focus is on delivering the first native Android experience of SmartGas (real-time overall and zone status, active alerts, zone and sensor registration, and sign-up/sign-in) on top of the deployed web services, together with the updated landing page. We believe it delivers immediate visibility of kitchen risks to homeowners and restaurant managers, and a clear way for visitors to learn about SmartGas and download the app. This will be confirmed when a user signs in on a physical Android device and sees the overall status and every zone in less than 5 seconds, confirms an active alert, and visitors download the app from the deployed landing page. |
| Sprint 1 Velocity | 69 Story Points |
| Sum of Story Points | 69 Story Points |

#### 4.2.1.2. Aspect Leaders and Collaborators

Los aspectos del Sprint 1 corresponden a los productos de su alcance y al informe. Cada aspecto tiene un líder responsable de su calidad y colaboradores. Todos los integrantes colaboran en la app Android, porque el enunciado exige que cada uno evidencie su participación en la construcción de la experiencia móvil.

| Team Member (Last Name, First Name) | GitHub Username | Landing Page Leader (L) / Collaborator (C) | Web Services Leader (L) / Collaborator (C) | Android App Leader (L) / Collaborator (C) | UX/UI Design Leader (L) / Collaborator (C) | Project Report Leader (L) / Collaborator (C) |
|:--|:--|:--:|:--:|:--:|:--:|:--:|
| Espinar Martínez, Gabriel Ferran | zzZero14 | L | C | C | C | C |
| Guevara Serrano, Diego Ismael | Digetto | C | C | L | C | C |
| Huaman Olivos, Yeira Shari | YeiShari | C | C | C | L | C |
| Rioja Nuñez, Franco Diego | FrancoDiegoR | C | C | C | C | L |
| Vivar Cesar, David Ignacio | DarkBeider20 | C | L | C | C | C |

#### 4.2.1.3. Sprint Backlog 1

El objetivo del Sprint 1 es entregar la primera versión de la app Android con el monitoreo en tiempo real, las alertas activas y el registro de zonas, sensores y usuarios, apoyada en los web services desplegados, y publicar el landing page actualizado con la sección de descarga de la app.

Board del Sprint 1: [Sprint 1 · SmartGas](#) <!-- TODO: reemplazar # por el enlace del board de Trello -->

<div align="center">
  <img alt="Board de Trello del Sprint 1" src="assets/86-Trello_Sprint1_Board.png" />
</div>

| User Story Id | User Story Title | Task Id | Task Title | Description | Estimation (Hours) | Assigned To | Status |
|:--|:--|:--|:--|:--|:--:|:--|:--|
| US07 | Ver el estado general de seguridad | T01 | Overall status card | Composable del banner de estado general y de los indicadores, con cálculo del estado a partir de los incidentes activos. | 6 | Diego Guevara | In-Process |
| US07 | Ver el estado general de seguridad | T02 | Dashboard data layer | `DashboardApiService` (Retrofit), `DashboardRepository` y `MonitoringViewModel` con `StateFlow`. | 6 | David Vivar | In-Process |
| US08 | Ver el estado de cada zona | T03 | Zones screen | Lista de zonas con estado, gas, temperatura y Filter Chips por estado. | 6 | Yeira Huaman | In-Process |
| US10 | Actualizar las lecturas automáticamente | T04 | Periodic refresh | Consulta cada 10 segundos con corrutinas, suspendida cuando la pantalla no está visible. | 4 | Diego Guevara | In-Process |
| US13 | Ver las alertas activas | T05 | Alerts screen | Lista de alertas activas ordenadas por severidad y fecha. | 5 | Franco Rioja | In-Process |
| US14 | Confirmar la recepción de una alerta | T06 | Confirm alert | Acción de confirmación con `PATCH /notifications/{id}/confirm` y actualización del estado en pantalla. | 4 | Franco Rioja | In-Process |
| US17 | Crear una zona | T07 | Create zone form | Formulario de nueva zona con manejo del error 409 por límite de plan. | 4 | Gabriel Espinar | To-Review |
| US18 | Registrar un sensor manualmente | T08 | Add sensor form | Formulario de registro con validación de código duplicado y de límite de plan. | 5 | Yeira Huaman | To-Review |
| US25 | Registrarse en la aplicación | T09 | Sign-up screen | Formulario de registro con selección de hogar o restaurante y aceptación de términos. | 5 | Gabriel Espinar | To-Review |
| US26 | Iniciar sesión | T10 | Sign-in screen and session | Pantallas de inicio de sesión y registro, `AccountRepository` y almacenamiento de la sesión con `SessionService`. | 6 | David Vivar | To-Review |
| — | Constraint general | T11 | Android project setup | Proyecto Kotlin con Jetpack Compose, Material 3, Navigation Compose, Retrofit, tema `SmartGasTheme` y recursos `strings.xml` en inglés y español. | 6 | Diego Guevara | Done |
| TS01–TS06, TS09 | Web services del Sprint 1 | T12 | Migrate web services | Migrar los web services al repositorio Backend de la organización del curso, revisar los endpoints y desplegarlos en Render. | 6 | David Vivar | To-Review |
| TS04 | Endpoint de recepción de lecturas | T13 | Severity unit tests | Pruebas unitarias de las reglas de severidad y de las transiciones de estado del incidente. | 5 | David Vivar | In-Process |
| US03 | Descargar la aplicación móvil | T14 | Get the app section | Nueva sección del landing page con capturas de la app y enlace de Firebase App Distribution, en inglés y español. | 5 | Gabriel Espinar | To-Review |
| US01 | Conocer la propuesta de valor | T15 | Update content and team | Actualizar la sección de equipo y reemplazar la característica de apagado automático por la respuesta guiada. | 3 | Gabriel Espinar | To-Review |
| US06 | Consultar los términos y condiciones | T16 | Terms page | Página de términos y condiciones enlazada desde el pie de página. | 2 | Franco Rioja | In-Process |
| US02, US04, US05 | Planes, contacto e idioma | T17 | Landing review | Verificar los precios, el formulario de contacto y el cambio de idioma heredados. | 2 | Gabriel Espinar | Done |
| SP01 | Spike ML Kit QR | T18 | QR proof of concept | Prueba de concepto con CameraX y ML Kit en dispositivo físico, e informe. | 12 | Yeira Huaman | To-Review |
| SP02 | Spike FCM vs OneSignal | T19 | Push proof of concept | Envío de un push de prueba desde el backend con la app cerrada, e informe comparativo. | 16 | Franco Rioja | To-Review |

#### 4.2.1.4. Development Evidence for Sprint Review

En el Sprint 1 se migró a la organización del curso el landing page desarrollado en Aplicaciones Web, se actualizó su sección de equipo y se desarrolló la primera versión de la app Android, organizada por bounded context (IAM, Kitchen Monitoring, Incidents y Subscriptions). Los web services se migraron al repositorio Backend con todo su historial (siete ramas y 26 commits), por lo que los commits de la base heredada pueden consultarse también en la organización del curso.

**Base heredada de Aplicaciones Web.** Los siguientes commits forman la base sobre la que se continúa el desarrollo (repositorios de la organización `upc-pre-2610-1ASI0730-12263-G2`):

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:--|:--|:--|:--|:--|:--|
| SmartGas-website | main | d1093d0 | feat: add index.html from branches | Integra las secciones del landing page. | 24/04/2026 |
| SmartGas-website | main | ee01c35 | feat: add responsive design css sections | Estilos responsive. | 24/04/2026 |
| SmartGas-api | feature/iam-profiles-settings | b713e10 | feat: implement authentication endpoints | Registro e inicio de sesión. | 12/06/2026 |
| SmartGas-api | feature/monitoring-sensors-readings | 291cd83 | feat: implement zone management endpoints | Endpoints de zonas. | 12/06/2026 |
| SmartGas-api | feature/monitoring-sensors-readings | b14c8b3 | feat: implement sensor management endpoints | Endpoints de sensores. | 12/06/2026 |
| SmartGas-api | feature/monitoring-sensors-readings | 0284a31 | feat: implement iot sensor reading flow | Recepción de lecturas y creación de incidentes. | 12/06/2026 |
| SmartGas-api | feature/incidents-alerts-dashboard | 27d66da | feat: implement incident management endpoints | Ciclo de vida del incidente. | 13/06/2026 |
| SmartGas-api | feature/incidents-alerts-dashboard | c741046 | feat: implement alerts and notifications | Alertas y notificaciones. | 13/06/2026 |
| SmartGas-api | feature/incidents-alerts-dashboard | 3bc5e1f | feat: implement dashboard summary endpoints | Resumen del dashboard. | 13/06/2026 |
| SmartGas-api | feature/subscriptions-plans-weather | dc69236 | feat: integrate external weather service | Integración con Open-Meteo. | 12/06/2026 |

**Commits del Sprint 1 (organización del curso).**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:--|:--|:--|:--|:--|:--|
| Frontend | main | 26f69ef | Initial commit | Proyecto Android generado con Jetpack Compose. | 06/10/2026 |
| Frontend | main | 17fa84e | fix: Remove boilerplate Compose code from MainActivity | Base de develop y de las ramas feature. | 06/10/2026 |
| Frontend | main | feaac00 | feat(shared): configure app entry, navigation, api client and shared layout | Navegación, cliente Retrofit, sesión, tema y componentes compartidos. | 06/10/2026 |
| Frontend | main | d726d61 | feat(kitchen-monitoring): implement zone monitoring and device management | Pantallas de monitoreo de zonas y de sensores (US08, US17, US18). | 06/10/2026 |
| Frontend | main | f103e6a | feat(incidents): implement dashboard overview, incidents, notifications and reports | Dashboard, incidentes y alertas (US07, US13, US14). | 06/10/2026 |
| Frontend | main | b3ecea8 | feat(subscriptions): implement subscription management and en/es internationalization | Planes y suscripción, textos en inglés y español. | 06/10/2026 |
| Frontend | main | fb4fedc | feat(iam): implement authentication, profile and settings management | Registro, inicio de sesión, perfil y configuración (US25, US26). | 06/10/2026 |
| Landing-Page | main | 8ec8da5 | chore: initialize landing page from base project | Migración del landing page de Aplicaciones Web. | 05/10/2026 |
| Landing-Page | feature/about-us | 4d0a567 | feat(our team): team members | Actualización de la sección del equipo (US01). | 05/10/2026 |
| Landing-Page | develop | bbea410 | Merge pull request #1 from upc-pre-202610-1ACC0238-2620-4949/feature/about-us | feat(our team): team members | 05/10/2026 |
| Landing-Page | feature/our-team | 72f481d | feat(our team): team members | Ajustes de la sección del equipo. | 06/10/2026 |

#### 4.2.1.5. Testing Suite Evidence for Sprint Review

Las pruebas de aceptación se escriben en Gherkin, un archivo `.feature` por User Story, a partir de los criterios de aceptación de la sección 2.4.1. Los archivos se ubican en `SmartGas.Api.Tests/Features` (ejecutados con Reqnroll y xUnit) para las Technical Stories, y en `app/src/test/resources/features` para las historias de la app Android. A continuación se presentan los archivos del Sprint 1.

```gherkin
# US07-overall-status.feature
Feature: US07 View the overall safety status
  As a user
  I want to see the overall safety status of my kitchen when I open the app
  So that I know in seconds whether everything is fine

  Scenario: All zones are safe
    Given all zones of the user have readings within their thresholds
    When the user opens the application
    Then the app shows the overall status "Safe"
    And the app shows the number of zones and online sensors

  Scenario: There is an active critical incident
    Given at least one zone has an active incident with severity "Critical"
    When the user opens the application
    Then the app shows the overall status "Critical"
    And the app shows the affected zone

  Scenario: User without sensors
    Given the user has not registered any sensor
    When the user opens the application
    Then the app indicates that there are no sensors
    And the app offers to register the first sensor
```

```gherkin
# US14-confirm-alert.feature
Feature: US14 Confirm the reception of an alert
  As a user
  I want to confirm that I received an alert
  So that there is evidence that I am handling it

  Scenario: Successful confirmation
    Given there is an unconfirmed alert
    When the user confirms its reception
    Then the system records the confirmation with date and time
    And the alert is shown as confirmed

  Scenario: Confirmation without connection
    Given the device has no connection
    When the user confirms the reception of an alert
    Then the app stores the confirmation locally
    And the app sends it when the connection is restored
```

```gherkin
# TS04-sensor-readings.feature
Feature: TS04 Sensor readings endpoint
  As a developer
  I want an endpoint that receives sensor readings and evaluates the thresholds
  So that incidents are detected automatically

  Scenario Outline: Reading evaluation
    Given the account has a gas threshold of 50 and a temperature threshold of 45
    When the sensor "GLP-ST-01" sends a POST to "/api/v1/sensor-readings" with gas <gas> and temperature <temperature>
    Then the response status is 201
    And the field "incidentCreated" is <created>
    And the field "severity" is "<severity>"

    Examples:
      | gas | temperature | created | severity |
      | 20  | 30          | false   |          |
      | 60  | 30          | true    | High     |
      | 80  | 30          | true    | Critical |
      | 20  | 60          | true    | Critical |

  Scenario: Unknown sensor
    Given there is no sensor with code "XX-000"
    When the sensor "XX-000" sends a reading
    Then the response status is 404
```

```gherkin
# US18-register-sensor.feature
Feature: US18 Register a sensor manually
  As a user
  I want to register a sensor with its code, name, type and zone
  So that I can start monitoring that area

  Scenario: Sensor registered
    Given the user enters a sensor code that is not registered and an existing zone
    When the user confirms the registration
    Then the system registers the sensor with status "Online" in that zone

  Scenario: Duplicated code
    Given the code "GLP-ST-01" already belongs to another sensor
    When the user confirms the registration
    Then the system rejects the registration
    And the system informs that the code is already in use

  Scenario: Plan sensor limit reached
    Given the user has reached the maximum number of sensors of the plan
    When the user confirms the registration
    Then the system rejects the registration
    And the system indicates the limit of the plan
```

**Pruebas unitarias planificadas**

| Producto | Clase de prueba | Clase o comportamiento verificado |
|:--|:--|:--|
| Web Services | `SensorReadingServiceTests` | Tipo de incidente y severidad (High al superar el umbral; Critical con gas ≥ 1,5 × umbral o temperatura ≥ 1,3 × umbral). |
| Web Services | `IncidentServiceTests` | Transiciones a Reviewed, Resolved y FalseAlarm. |
| Web Services | `PlanLimitServiceTests` | Rechazo de zonas y sensores al alcanzar el límite del plan. |
| App Android | `MonitoringViewModelTest` | Cálculo del estado general y manejo de error con datos guardados. |
| App Android | `AuthViewModelTest` | Inicio de sesión exitoso y credenciales inválidas. |

Estas pruebas corresponden a la tarea T13, que sigue en curso al cierre del Sprint 1; sus commits se registrarán en el Sprint Review del Sprint 2.

#### 4.2.1.6. Execution Evidence for Sprint Review

En el Sprint 1 se dispone del landing page migrado y desplegado en Netlify y de la primera versión de la app Android con las pantallas core.

**Landing Page.** La versión desplegada presenta la propuesta de valor, los beneficios, las características, los planes, el equipo y el contacto, con selector de idioma.

<div align="center">
  <img alt="Landing page desplegada" src="assets/87-Landing_Desplegada.png" />
</div>

Diseño de la nueva sección *Get the SmartGas app* (tarea T14, en revisión; se publicará al aprobarse):

<div align="center">
  <img alt="Sección Get the SmartGas app" src="assets/36-Landing_Mockup_GetTheApp.png" />
</div>

**App Android.** Pantallas de la primera versión de la app ejecutándose en un dispositivo físico y conectada a los web services: inicio de sesión, registro (con selección de tipo de cuenta), dashboard con el estado general y las zonas monitoreadas, monitoreo de zonas con filtros por estado y límite del plan, gestión de dispositivos IoT e incidentes con sus pestañas de activos, historial y notificaciones. Todas las pantallas incluyen el selector de idioma EN/ES.

<div align="center">
  <img alt="Pantallas de la app Android del Sprint 1" src="assets/88-App_Android_Sprint1.png" width="600" />
</div>

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

Los web services documentan sus endpoints con OpenAPI 3.0 mediante Swashbuckle. En el Sprint 1 se revisaron y documentaron los endpoints que consume la app Android, que corresponden a las Technical Stories TS01 a TS06 y TS09, es decir, 7 de las 12 Technical Stories del producto. El repositorio Backend ya incluye además, heredados de Aplicaciones Web, los endpoints de perfil y contacto de emergencia (TS07), planes y suscripciones (TS08) y clima externo (TS10), por lo que implementa 10 de las 12 Technical Stories (83 %); se documentarán formalmente en los sprints en que se integran en la app. Quedan pendientes el envío de push con FCM (TS11, Sprint 2) y el reporte de seguridad (TS12, Sprint 4).

- **Repositorio:** https://github.com/upc-pre-202610-1ACC0238-2620-4949/Backend (migrado con su historial desde el repositorio de Aplicaciones Web)
- **Documentación desplegada:** https://smartgas-api-abop.onrender.com/swagger/index.html

| Endpoint | Verbo | Parámetros | Acción implementada | Respuesta |
|:--|:--|:--|:--|:--|
| `/api/v1/auth/sign-up` | POST | Body: email, password, fullName, businessName, phone, district, role | Registra una cuenta con plan Basic. | 201 AuthResponse · 409 correo duplicado |
| `/api/v1/auth/sign-in` | POST | Body: email, password | Valida las credenciales. | 200 AuthResponse · 401 |
| `/api/v1/profiles/{accountId}` | GET, PATCH | Path: accountId | Consulta y actualiza el perfil. | 200 ProfileResponse · 404 |
| `/api/v1/settings/{accountId}` | GET, PATCH | Path: accountId; body: language, darkMode, notificationsEnabled, gasThreshold, temperatureThreshold | Consulta y actualiza umbrales y preferencias. | 200 SettingResponse · 404 |
| `/api/v1/emergency-contacts/{accountId}` | GET, PATCH | Path: accountId; body: name, phone, email | Gestiona el contacto de emergencia. | 200 · 404 |
| `/api/v1/zones` | GET, POST | Query: accountId; body: accountId, name, description, sensitivity | Lista y crea zonas. | 200 / 201 · 409 límite de plan |
| `/api/v1/sensors` | GET, POST | Query: accountId; body: accountId, zoneId, code, name, type | Lista y registra sensores. | 200 / 201 · 409 |
| `/api/v1/sensors/{id}` | PATCH | Path: id; body: name, zoneId, status | Actualiza un sensor. | 200 · 404 |
| `/api/v1/sensor-readings` | GET, POST | Query: accountId; body: sensorCode, gasLevel, temperature | Consulta lecturas y registra una lectura con evaluación de umbrales. | 200 / 201 SensorReadingResponse · 404 |
| `/api/v1/incidents` | GET | Query: accountId | Lista los incidentes. | 200 |
| `/api/v1/incidents/{id}/review`, `/resolve`, `/false-alarm` | PATCH | Path: id | Cambia el estado del incidente. | 200 · 404 |
| `/api/v1/alerts` | GET | Query: accountId | Lista las alertas. | 200 |
| `/api/v1/notifications` | GET | Query: accountId | Lista las notificaciones. | 200 |
| `/api/v1/notifications/{id}/read`, `/confirm` | PATCH | Path: id | Marca como leída o confirmada. | 200 · 404 |
| `/api/v1/dashboard/summary/{accountId}` | GET | Path: accountId | Resumen del estado de seguridad. | 200 DashboardSummaryResponse · 404 |

**Ejemplo de interacción: registro de una lectura que genera un incidente crítico**

```http
POST /api/v1/sensor-readings HTTP/1.1
Host: smartgas-api-abop.onrender.com
Content-Type: application/json
Accept-Language: en-US

{ "sensorCode": "GLP-ST-01", "gasLevel": 78, "temperature": 29 }
```

```http
HTTP/1.1 201 Created
{
  "id": 1542, "accountId": 7, "zoneId": 3, "sensorId": 5,
  "gasLevel": 78, "temperature": 29, "createdAt": "2026-10-05T15:42:05Z",
  "incidentCreated": true, "incidentId": 128, "incidentType": "GasLeak",
  "severity": "Critical", "sensorStatus": "Critical", "zoneStatus": "Critical"
}
```

La lectura supera 1,5 veces el umbral de gas de la cuenta (50), por lo que el incidente se registra con severidad Critical y la zona cambia a ese estado.

**Capturas de la documentación en Swagger UI**

<div align="center">
  <img alt="Swagger UI 1" src="assets/89-Swagger_1.png" />
  <br><br>
  <img alt="Swagger UI 2" src="assets/90-Swagger_2.png" />
  <br><br>
  <img alt="Swagger UI 3" src="assets/91-Swagger_3.png" />
  <br><br>
  <img alt="Swagger UI 4" src="assets/92-Swagger_4.png" />
</div>

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

En el Sprint 1 se realizaron las siguientes actividades de despliegue:

| Producto | Plataforma | URL | Estado |
|:--|:--|:--|:--|
| Landing Page | Netlify | https://smartgas-landingpage.netlify.app/ | Desplegado |
| Web Services | Render (Docker) + PostgreSQL | https://smartgas-api-abop.onrender.com/swagger/index.html | Desplegado |
| App Android | Dispositivo físico (APK de depuración desde Android Studio) | — | Primera versión ejecutable |

1. **Landing page.** Se importó el proyecto de Aplicaciones Web al repositorio Landing-Page, se conectó el repositorio con Netlify y se verificó el sitio en escritorio y en móvil.
2. **Web services.** Se migró el código con su historial al repositorio Backend; el servicio de Render se mantiene conectado al repositorio de Aplicaciones Web y se reconectará al repositorio Backend en el Sprint 2, se configuró la variable `ConnectionStrings__DefaultConnection` y se verificaron Swagger y el endpoint `GET /api/v1/plans`. Como Render suspende los servicios gratuitos tras un periodo sin tráfico, la primera solicitud después de la inactividad puede tardar alrededor de un minuto; la app muestra un indicador de carga durante ese tiempo.
3. **App Android.** Se ejecutó la app en dispositivos físicos desde Android Studio. La URL base de los web services se define en `Constants.BASE_URL`; para conectarse al despliegue de Render debe apuntar a `https://smartgas-api-abop.onrender.com/api/v1/`. La distribución con Firebase App Distribution se realizará en el Sprint 2, junto con las notificaciones push.

<table>
  <tr>
    <td align="center"><img alt="Landing page desplegada en Netlify" src="assets/93-Deploy_Netlify_Landing.jpg" width="380" /><br><em>Landing page en Netlify</em></td>
    <td align="center"><img alt="Web services desplegados en Render" src="assets/94-Deploy_Render_Swagger.png" width="380" /><br><em>Web services en Render</em></td>
  </tr>
</table>

#### 4.2.1.9. Team Collaboration Insights during Sprint

Durante el Sprint 1 el equipo creó en cada repositorio las ramas `main` y `develop` y una rama feature por bounded context (en Frontend: `feature/frontend-base-config-deployment`, `feature/monitoring-devices`, `feature/incidents-dashboard-reports`, `feature/subscriptions-i18n-accessibility` y `feature/iam-profile-settings`). En Landing-Page, la actualización del equipo se integró a develop mediante el pull request #1. En Frontend, la primera versión de la app se integró directamente en main; a partir del Sprint 2 cada feature se integrará mediante pull request hacia develop, revisado por otro integrante. La coordinación se realizó en Discord y en el board de Trello.

<div align="center">
  <img alt="Commits por integrante en los repositorios del curso" src="assets/95-Commits_Sprint1_Chart.png" />
</div>

*Fuente: historial de git de los repositorios SmartGas-Report, Frontend y Landing-Page (todas las ramas, sin commits de merge), al 6 de octubre de 2026. El repositorio Backend no se incluye porque su historial corresponde al desarrollo de Aplicaciones Web.*

El gráfico muestra que la participación en el informe está distribuida entre los cinco integrantes, mientras que el código del Sprint 1 se concentró en pocos integrantes: Franco Rioja registró los siete commits de la app Android y Yeira Huaman y Diego Guevara los del landing page. Como acción de mejora para el Sprint 2, cada integrante desarrollará al menos una User Story de la app en su propia rama feature y la integrará mediante pull request, para que la contribución al código quede registrada de forma equilibrada.

### 4.2.2. Sprint 2

#### 4.2.2.1. Sprint Planning 2

El Sprint 2 corresponde a la entrega AV2. Su planificación tomó como insumos el feedback del TB1, la retrospectiva del Sprint 1 y el requisito del AV2: app Android conectada a los web services desplegados, landing page actualizado con el equipo y los videos, y la app en Flutter con un avance del 30 %.

| Sprint # | Sprint 2 |
|:--|:--|
| **Sprint Planning Background** | |
| Date | 2026-10-07 |
| Time | 08:00 PM |
| Location | Reunión virtual en Discord |
| Prepared By | Rioja Nuñez, Franco Diego |
| Attendees (to planning meeting) | Espinar Martínez, Gabriel Ferran / Guevara Serrano, Diego Ismael / Huaman Olivos, Yeira Shari / Rioja Nuñez, Franco Diego / Vivar Cesar, David Ignacio |
| Sprint n – 1 Review Summary | En el TB1 se presentaron el landing page desplegado, los web services desplegados y la primera versión de las pantallas core de la app Android. Quedó pendiente conectar todas las pantallas a los web services y distribuir la app. |
| Sprint n – 1 Retrospective Summary | El código del Sprint 1 se concentró en pocos integrantes. El equipo acordó que cada integrante desarrolle su bounded context en su propia rama, lo suba desde su cuenta y lo integre mediante pull request. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | Our focus is on connecting every Android screen to the deployed web services (incidents, notifications, history, reports, settings and plans), allowing users to create, edit and delete zones and sensors, and starting the Flutter app. We believe it delivers a usable monitoring experience backed by real data. This will be confirmed when a user installs the APK, signs in, manages a zone and its sensors and receives an alert generated from a sensor reading. |
| Sprint 2 Velocity | 55 Story Points |
| Sum of Story Points | 55 Story Points |

#### 4.2.2.2. Aspect Leaders and Collaborators

A partir de este sprint se agrega la app en Flutter como aspecto del proyecto.

| Team Member (Last Name, First Name) | GitHub Username | Landing Page L/C | Web Services L/C | Android App L/C | Flutter App L/C | UX/UI Design L/C | Project Report L/C |
|:--|:--|:--:|:--:|:--:|:--:|:--:|:--:|
| Espinar Martínez, Gabriel Ferran | zzZero14 | L | C | C | C | C | C |
| Guevara Serrano, Diego Ismael | Digetto | C | C | L | C | C | C |
| Huaman Olivos, Yeira Shari | YeiShari | C | C | C | C | L | C |
| Rioja Nuñez, Franco Diego | FrancoDiegoR | C | C | C | C | C | L |
| Vivar Cesar, David Ignacio | DarkBeider20 | C | L | C | L | C | C |

#### 4.2.2.3. Sprint Backlog 2

El objetivo del Sprint 2 es conectar la app Android a los web services desplegados, completar las pantallas de incidentes, notificaciones, historial, reportes, configuración y planes, implementar el CRUD de zonas y sensores, publicar el landing page actualizado e iniciar la app en Flutter.

<div align="center">
  <img alt="Board de Trello del Sprint 2" src="assets/96-Trello_Sprint2_Board.png" />
</div>

| User Story Id | User Story Title | Task Id | Task Title | Description | Estimation (Hours) | Assigned To | Status |
|:--|:--|:--|:--|:--|:--:|:--|:--|
| US14 | Generar evento de anomalía | T01 | Incident Detection context | Capas de dominio, datos y presentación del bounded context Incident Detection. | 6 | Gabriel Espinar | Done |
| US17, US18, US26 | Confirmar y atender alertas | T02 | Incident Prevention & Notification context | Notificaciones del dispositivo, confirmación y atención de alertas. | 6 | Gabriel Espinar | Done |
| US22, US23, US24 | Configurar límites, contactos y preferencias | T03 | IAM domain and services | Modelos `Account`, `SafetySettings`, `EmergencyContact` y `NotificationPreferences`, `AuthService`, `SettingsService` y `ProfileService`. | 8 | Yeira Huaman | Done |
| US05, US06 | Registrar sensor y asociarlo a una zona | T04 | Kitchen Monitoring data | Repositorios y conexión de las pantallas de Kitchen Monitoring con los web services. | 6 | Diego Guevara | Done |
| US19, US20 | Consultar y filtrar el historial | T05 | Navigation and history | Conexión de las pantallas de autenticación, inicio, alertas, historial, ajustes, planes y reportes. | 5 | David Vivar | Done |
| US21 | Generar reporte de seguridad | T06 | Security reports screen | Pantalla de reportes del bounded context Post-Incident Procedures. | 4 | David Vivar | Done |
| US25 | Guardar datos locales | T07 | Home dashboard and session | Dashboard de inicio y sesión conectada al modelo de cuenta de IAM. | 4 | David Vivar | Done |
| — | Gestión de suscripción | T08 | Plans screen | Pantalla de planes, `SubscriptionRepository` y módulo de dependencias. | 4 | David Vivar | Done |
| US05, US06 | CRUD de zonas y sensores | T09 | Zone and sensor editing | Editar y eliminar zonas y eliminar sensores desde la app. | 5 | David Vivar | Done |
| TS04, TS05 | API de alertas e integración externa | T10 | Web services update | Detalle de ubicación del sensor, endpoints `GET`, `PUT` y `DELETE` de zonas y sensores, y conexión mediante `DATABASE_URL`. | 6 | David Vivar | Done |
| — | Distribución de la app | T11 | Android APK pipeline | Workflow de GitHub Actions que compila el APK de depuración. | 3 | David Vivar | Done |
| — | App Flutter (30 %) | T12 | Flutter app base | Inicio de sesión, inicio, zonas y alertas consumiendo los web services. | 8 | David Vivar | Done |
| US01 | Conocer la propuesta de valor | T13 | Landing base and language | Estructura, estilos y cambio de idioma del landing page. | 4 | Franco Rioja | Done |
| US01 | Conocer la propuesta de valor | T14 | Hero and about us | Hero y sección Nosotros. | 3 | Yeira Huaman | Done |
| US01 | Conocer la propuesta de valor | T15 | About and benefits | Secciones Nosotros y Beneficios. | 3 | Diego Guevara | Done |
| US02 | Conocer los planes | T16 | Features and plans | Secciones de características y planes. | 3 | Gabriel Espinar | Done |
| US01 | Conocer al equipo | T17 | Videos, team and contact | Videos, equipo actual y formulario de contacto. | 3 | David Vivar | Done |

#### 4.2.2.4. Development Evidence for Sprint Review

En el Sprint 2 cada integrante subió su bounded context de la app Android desde su propia cuenta, y cada uno desarrolló una sección del landing page.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:--|:--|:--|:--|:--|:--|
| Frontend | main | 9d6f84d | feat(iam): Add IamDataModule for dependency injection of services and repositories | Inyección de dependencias de IAM. | 13/11/2026 |
| Frontend | main | 0eb9ac0 | feat(iam): Add domain model classes for Account, AccountSettings, EmergencyContact, NotificationPreferences, Profile, SafetySettings, and AccountActivity | Modelo de dominio de IAM. | 13/11/2026 |
| Frontend | main | 28b510d | feat(iam): Implement presentation layer for authentication with Login and Register ViewModels | ViewModels de autenticación. | 13/11/2026 |
| Frontend | main | d76c30c | feat(iam): Add AccountRepository and ProfileService for authentication and profile management | Repositorio de cuentas y perfil. | 13/11/2026 |
| Frontend | main | db864e3 | feat(iam): Add AuthService and SettingsService for authentication and settings management | Servicios de autenticación y ajustes. | 13/11/2026 |
| Frontend | main | 05087e9 | Integrar datos de Kitchen Monitoring | Capa de datos de Kitchen Monitoring. | 13/11/2026 |
| Frontend | main | 6d33918 | Conectar pantallas de Kitchen Monitoring | Pantallas de zonas y sensores conectadas. | 13/11/2026 |
| Frontend | main | 2c625e4 | feat(incident-detection): Add Incident Detection bounded context | Bounded context Incident Detection. | 13/11/2026 |
| Frontend | main | 425478e | feat(incident-prevention-notification): Add Incident Prevention Notification bounded context | Bounded context de notificaciones. | 13/11/2026 |
| Frontend | main | eae0db7 | feat(subscriptions): add plans screen, subscription repository and DI module | Planes y suscripción. | 13/11/2026 |
| Frontend | main | 3742a53 | feat(post-incident): add security reports screen | Reportes de seguridad. | 13/11/2026 |
| Frontend | main | f44b555 | feat(shared): add home dashboard and connect session to the IAM account model | Dashboard de inicio y sesión. | 13/11/2026 |
| Frontend | main | 5b07507 | feat(navigation): connect auth, home, alerts, history, settings, plans and reports screens | Navegación entre pantallas. | 13/11/2026 |
| Frontend | main | 7c3cb4c | chore(config): point the API base URL to the Render deployment | URL de los web services desplegados. | 13/11/2026 |
| Frontend | main | 315b7ed | feat(kitchen-monitoring): edit and delete zones and delete sensors | CRUD de zonas y sensores. | 13/11/2026 |
| Frontend | main | fc16419 | ci: build the debug APK with GitHub Actions | Compilación automática del APK. | 13/11/2026 |
| Backend | main | c2bce74 | feat(mobile): add sensor location detail and align responses with the Android app | Respuestas alineadas con la app. | 13/11/2026 |
| Backend | main | 41ff6a7 | feat(config): read the database connection from DATABASE_URL | Conexión a PostgreSQL en Render. | 13/11/2026 |
| Backend | main | 103007c | feat(monitoring): add get by id, update and delete endpoints for zones and sensors | Endpoints del CRUD. | 13/11/2026 |
| Frontend-Flutter | main | b49b60f | feat: add SmartGas Flutter app base (login, home, zones and alerts) | Base de la app Flutter. | 13/11/2026 |
| Landing-Page | main | 4bd5b42 | Change language to Spanish and update metadata | Idioma y metadatos. | 13/11/2026 |
| Landing-Page | main | 75ab5e1 | feat(about-us): add changes | Sección Nosotros. | 13/11/2026 |
| Landing-Page | main | 3469bde | feat(landing): add about and benefits sections | Nosotros y Beneficios. | 13/11/2026 |
| Landing-Page | main | 0c7e778 | feat(landing): add features and pricing plans sections | Características y planes. | 13/11/2026 |
| Landing-Page | main | 6dc8e89 | feat(landing): add videos, team and contact sections | Videos, equipo y contacto. | 13/11/2026 |
| Landing-Page | main | cf5f9b2 | Landing: ajusta grafica a 24 h, beneficio de historial y enlaces de secciones | Ajustes finales. | 13/11/2026 |

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

```gherkin
# US17-confirm-alert.feature
Feature: US17 Confirm a received alert
  As a user
  I want to confirm that I received an alert
  So that my emergency contact knows I am aware of the incident

  Scenario: The user confirms an active alert
    Given the user has an active notification for a gas incident
    When the user taps "Confirm"
    Then the app sends PATCH /notifications/{id}/confirm
    And the alert is shown as confirmed
```

```gherkin
# US05-delete-zone.feature
Feature: Delete a zone
  Scenario: The zone has no sensors
    Given the user owns a zone without sensors
    When the user deletes the zone
    Then the API responds 204 No Content
    And the zone disappears from the list

  Scenario: The zone still has sensors
    Given the user owns a zone with at least one sensor
    When the user deletes the zone
    Then the API responds 409 Conflict
    And the app shows "The zone still has sensors."
```

#### 4.2.2.6. Execution Evidence for Sprint Review

Al cierre del Sprint 2 la app Android funciona en un dispositivo físico conectada a los web services de Render: inicio de sesión y registro, inicio con el estado general, zonas y sensores con su CRUD, incidentes, alertas, historial, reportes, ajustes y planes. El landing page actualizado muestra el equipo actual, los videos y las secciones desarrolladas por cada integrante, y la app Flutter permite iniciar sesión y consultar el inicio, las zonas y las alertas.

<div align="center">
  <img alt="Landing page desplegada" src="assets/87-Landing_Desplegada.png" />
</div>

#### 4.2.2.7. Services Documentation Evidence for Sprint Review

En el Sprint 2 se agregaron los endpoints que completan el CRUD de zonas y sensores. Se documentan con OpenAPI en https://backend-rxmh.onrender.com/swagger/index.html.

| Endpoint | Verbo | Parámetros | Acción implementada | Respuesta |
|:--|:--|:--|:--|:--|
| `/api/v1/zones/{id}` | GET | Path: id | Consulta una zona con sus sensores. | 200 ZoneResponse · 404 |
| `/api/v1/zones/{id}` | PUT | Path: id; body: name, description, sensitivity | Actualiza una zona. | 200 · 400 nombre vacío · 404 |
| `/api/v1/zones/{id}` | DELETE | Path: id | Elimina una zona sin sensores. | 204 · 404 · 409 zona con sensores |
| `/api/v1/sensors/{id}` | GET | Path: id | Consulta un sensor. | 200 SensorResponse · 404 |
| `/api/v1/sensors/{id}` | DELETE | Path: id | Elimina un sensor. | 204 · 404 |

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

| Producto | Plataforma | URL | Estado |
|:--|:--|:--|:--|
| Landing Page | Netlify | https://smartgas-landingpage.netlify.app/ | Actualizado |
| Web Services | Render (Docker) + PostgreSQL | https://backend-rxmh.onrender.com/swagger/index.html | Desplegado desde el repositorio Backend |
| App Android | GitHub Actions (APK de depuración) | Artifact `SmartGas-debug-apk` | Compilación automática |

1. **Web services.** Se creó el servicio Docker de Render a partir del repositorio Backend de la organización y una base de datos PostgreSQL. La conexión se configura con la variable `DATABASE_URL`, que el backend convierte en cadena de conexión de Npgsql.
2. **App Android.** `Constants.BASE_URL` apunta a `https://backend-rxmh.onrender.com/api/v1/`. El workflow `android-apk.yml` compila el APK en cada push y lo publica como artifact.

#### 4.2.2.9. Team Collaboration Insights during Sprint

Siguiendo el acuerdo de la retrospectiva, en el Sprint 2 cada integrante subió su bounded context de la app Android desde su propia cuenta: Yeira Huaman IAM, Diego Guevara Kitchen Monitoring, Gabriel Espinar Incident Detection e Incident Prevention & Notification, y David Vivar la integración con los web services, Subscriptions y Post-Incident Procedures. En el landing page los cinco integrantes subieron una sección cada uno.

### 4.2.3. Sprint 3

#### 4.2.3.1. Sprint Planning 3

El Sprint 3 corresponde al Trabajo Final. Sus insumos fueron el feedback del AV2 y el requisito del TF: flujo completo con registro por segmento y términos y condiciones, CRUD completo en Android y en Flutter, al menos 20 datos reales en la base de datos, los cuatro requisitos del Project Statement y la distribución con Firebase App Distribution.

| Sprint # | Sprint 3 |
|:--|:--|
| **Sprint Planning Background** | |
| Date | 2026-11-14 |
| Time | 08:00 PM |
| Location | Reunión virtual en Discord |
| Prepared By | Rioja Nuñez, Franco Diego |
| Attendees (to planning meeting) | Espinar Martínez, Gabriel Ferran / Guevara Serrano, Diego Ismael / Huaman Olivos, Yeira Shari / Rioja Nuñez, Franco Diego / Vivar Cesar, David Ignacio |
| Sprint n – 1 Review Summary | En el AV2 se presentó la app Android conectada a los web services, el landing page actualizado y la app Flutter al 30 %. El docente pidió mostrar en el TF los dos cambios principales respecto al AV2, el sprint con sus engineering tasks en el documento y en la herramienta, el avance de cada integrante en las dos apps, el landing anterior frente al actual y un CRUD completo; además, usar Android para el segmento hogar y Flutter para el segmento restaurante. |
| Sprint n – 1 Retrospective Summary | La app Flutter avanzó menos que la nativa. El equipo acordó repartir la app Flutter en cuatro partes sin archivos compartidos, una por integrante, para que cada una se integre por pull request en cualquier orden. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | Our focus is on completing the Flutter app for restaurant administrators (sign-up with terms and conditions, persistent session, offline zones, full zone and sensor CRUD and QR registration with the camera), adding the terms and conditions to the Android app, loading real demo data and distributing both apps with Firebase App Distribution. We believe it delivers a complete product for both customer segments. This will be confirmed when the instructor installs both apps from Firebase App Distribution, signs up accepting the terms and creates, edits and deletes a zone and a sensor. |
| Sprint 3 Velocity | 27 Story Points |
| Sum of Story Points | 27 Story Points |

#### 4.2.3.2. Aspect Leaders and Collaborators

| Team Member (Last Name, First Name) | GitHub Username | Landing Page L/C | Web Services L/C | Android App L/C | Flutter App L/C | UX/UI Design L/C | Project Report L/C |
|:--|:--|:--:|:--:|:--:|:--:|:--:|:--:|
| Espinar Martínez, Gabriel Ferran | zzZero14 | L | C | C | C | C | C |
| Guevara Serrano, Diego Ismael | Digetto | C | C | L | C | C | C |
| Huaman Olivos, Yeira Shari | YeiShari | C | C | C | C | L | C |
| Rioja Nuñez, Franco Diego | FrancoDiegoR | C | C | C | C | C | L |
| Vivar Cesar, David Ignacio | DarkBeider20 | C | L | C | L | C | C |

#### 4.2.3.3. Sprint Backlog 3

El objetivo del Sprint 3 es completar la app Flutter para el segmento restaurante, agregar los términos y condiciones en Android, cargar datos reales y distribuir ambas apps con Firebase App Distribution.

Board del Sprint 3: [SmartGas · Sprint 3](https://trello.com/b/qzRuywEt/smartgas-sprint-3)

| User Story Id | User Story Title | Task Id | Task Title | Description | Estimation (Hours) | Assigned To | Status |
|:--|:--|:--|:--|:--|:--:|:--|:--|
| US01 | Registrarse en la app | T01 | Sign-up page by segment (Flutter) | Registro con selección de hogar o restaurante y campos opcionales por rol. | 5 | Yeira Huaman | Done |
| US01 | Registrarse en la app | T02 | Terms acceptance in sign-up (Flutter) | Casilla obligatoria de términos con enlace a la página de términos. | 3 | Yeira Huaman | Done |
| US01 | Registrarse en la app | T03 | Terms and conditions screen (Android) | Pantalla de términos en español e inglés, abierta desde el registro y desde Ajustes. | 4 | David Vivar | Done |
| US02 | Iniciar sesión | T04 | Persistent session (Flutter) | Guardar la cuenta con `shared_preferences` y restaurar la sesión al abrir la app. | 4 | Franco Rioja | Done |
| US03 | Gestionar perfil | T05 | Account tab (Flutter) | Pestaña Cuenta con los datos del usuario, su segmento y acceso a los términos. | 3 | Franco Rioja | Done |
| US04 | Cerrar sesión | T06 | Sign out (Flutter) | Cerrar sesión y borrar los datos guardados en el teléfono. | 2 | Franco Rioja | Done |
| US08 | Ver sensores registrados | T07 | Offline zones (Flutter) | Guardar las zonas en el teléfono y mostrarlas sin conexión. | 3 | Franco Rioja | Done |
| US08 | Ver sensores registrados | T08 | Zones CRUD (Flutter) | Crear, editar y eliminar zonas, con el manejo de la zona que aún tiene sensores. | 6 | Diego Guevara | Done |
| US07 | Configurar sensor | T09 | Edit and delete sensors (Flutter) | Editar o eliminar un sensor desde el detalle de la zona. | 4 | Gabriel Espinar | Done |
| US27 | Usar cámara para registrar sensor | T10 | QR sensor registration (Flutter) | Escaneo del QR con `mobile_scanner` y formulario del sensor prellenado. | 6 | Gabriel Espinar | Done |
| — | Distribución de las apps | T11 | Flutter APK pipeline | Workflow que analiza el código y compila el APK en cada push. | 4 | David Vivar | Done |
| — | Distribución de las apps | T12 | Firebase App Distribution | Proyecto `smartgas-fire`, las dos apps y el grupo de verificadores `docentes`. | 4 | David Vivar | Done |
| — | Datos reales | T13 | Demo data for both segments | Script que carga 2 cuentas, 6 zonas, 9 sensores y 12 lecturas. | 3 | David Vivar | Done |
| — | Validación | T14 | Validation interviews | Entrevistas de validación con usuarios de ambos segmentos. | 6 | Gabriel Espinar, Franco Rioja | Done |
| — | Informe | T15 | Report for the TF | Sprints 2 y 3, insights y conclusiones. | 6 | Franco Rioja, David Vivar | Done |

#### 4.2.3.4. Development Evidence for Sprint Review

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:--|:--|:--|:--|:--|:--|
| Frontend | feature/terms-and-conditions | 67b3aee | feat(iam): add terms and conditions screen, open it from sign-up and settings | Términos y condiciones en Android (US01). | 24/11/2026 |
| Frontend | feature/terms-and-conditions | 812c755 | ci: distribute the APK with Firebase App Distribution from main | Distribución desde main. | 24/11/2026 |
| Frontend-Flutter | develop | a43c7a7 | ci: build the Flutter debug APK with GitHub Actions | Compilación automática del APK. | 24/11/2026 |
| Frontend-Flutter | develop | 4abb333 | build: update the Android Gradle Plugin to 9.1.1 and Gradle to 9.5.0 | Versiones exigidas por Flutter 3.50. | 24/11/2026 |
| Frontend-Flutter | develop | cde0b42 | ci: distribute the APK with Firebase App Distribution from main | Distribución desde main. | 24/11/2026 |
| Frontend-Flutter | develop | a705bcd | feat: sesión persistente, zonas sin conexión, cuenta, términos y lectura de QR | Almacenamiento local, cuenta y términos (US02, US03, US04, US08). | 01/12/2026 |
| Frontend-Flutter | feature/iam | 2a4b33a | feat(iam): add registration page and integrate terms acceptance in login | Registro con términos (US01). | 01/12/2026 |
| Frontend-Flutter | feature/iam | 5d44daa | feat(auth): implement sign-up functionality with role and optional fields | Registro por segmento (US01). | 01/12/2026 |
| Frontend-Flutter | feature/iam | e261deb | feat(account): add JSON serialization and role-based segment labeling | Modelo de cuenta. | 01/12/2026 |
| Frontend-Flutter | feature/zones-crud | e00a222 | feat(kitchen-monitoring): create, edit and delete zones | CRUD de zonas (US08). | 01/12/2026 |
| Frontend-Flutter | feature/sensors-crud-qr | 8a86b14 | feat(kitchen-monitoring): register sensors by scanning their QR with the camera, edit and delete them | Sensores y QR (US07, US27). | 01/12/2026 |
| Backend | main | 7ae96c1 | chore(scripts): add demo data seed for both customer segments | Datos reales para ambos segmentos. | 24/11/2026 |

Pull requests del sprint: Frontend #3 y #4; Frontend-Flutter #1 (feature/iam), #2 (feature/zones-crud), #3 (feature/sensors-crud-qr) y #4 (develop → main).

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

```gherkin
# US01-sign-up-terms.feature
Feature: US01 Sign up in the app
  As a user
  I want to create an account choosing my segment
  So that I can monitor my home or restaurant

  Scenario: The user accepts the terms
    Given the user fills in valid data and chooses "Restaurant administrator"
    And the user checks "I accept the terms and conditions"
    When the user taps "Create account"
    Then the API responds 201 Created
    And the app opens the home screen

  Scenario: The user does not accept the terms
    Given the user fills in valid data
    And the terms checkbox is not checked
    Then the "Create account" button is disabled
```

```gherkin
# US27-register-sensor-qr.feature
Feature: US27 Use the camera to register a sensor
  Scenario: The QR code is valid
    Given the user opens a zone and taps "Add sensor"
    And the user grants camera permission
    When the user scans a SmartGas QR code
    Then the sensor form is filled with its code and type
    And saving it sends POST /sensors and shows the sensor in the zone
```

```gherkin
# US08-offline-zones.feature
Feature: US08 View registered zones without connection
  Scenario: There is no connection
    Given the user opened the zones list at least once
    And the phone has no connection
    When the user opens the zones list
    Then the app shows the saved zones
    And the app shows a banner saying the data may be outdated
```

#### 4.2.3.6. Execution Evidence for Sprint Review

Al cierre del Sprint 3 SmartGas cuenta con dos apps que comparten los web services: la app Android para el segmento hogar y la app Flutter para el segmento restaurante. En ambas el usuario se registra eligiendo su segmento y aceptando los términos, que puede volver a consultar desde Ajustes (Android) o Cuenta (Flutter), y gestiona zonas y sensores con el CRUD completo. En Flutter puede además registrar sensores escaneando su QR y consultar sus zonas sin conexión.

**Cumplimiento de los requisitos del Project Statement**

| Requisito | App Android | App Flutter |
|:--|:--|:--|
| Almacenamiento local | Sesión, preferencias y último estado del inicio. | Sesión, último correo y zonas guardadas con `shared_preferences`. |
| Recurso del dispositivo | Cámara para el QR, vibración, notificaciones y marcador telefónico. | Cámara para escanear el QR del sensor (`mobile_scanner`). |
| Backend | API REST en ASP.NET Core con PostgreSQL, desplegada en Render. | La misma API. |
| Servicio externo | Clima exterior de Open-Meteo, consultado por el backend. | Firebase App Distribution para la entrega de ambas apps. |

**Datos reales cargados.** La base de datos contiene dos cuentas de demostración, una por segmento, sin textos repetidos:

| Segmento | Cuenta | Zonas | Sensores |
|:--|:--|:--|:--|
| Hogar | Lucía Paredes Rojas (Surco) | Cocina familiar, Lavandería con terma | HOG-CK-01, HOG-CK-02, HOG-LV-03 |
| Restaurante | Carlos Quispe Mendoza, Cevichería El Muelle (Chorrillos) | Cocina caliente, Zona de freidoras, Almacén de balones, Parrilla de mariscos | MUE-CC-01, MUE-CC-02, MUE-FR-03, MUE-AL-04, MUE-AL-05, MUE-PA-06 |

En total se cargaron 31 registros: 2 cuentas, 2 contactos de emergencia, 6 zonas, 9 sensores y 12 lecturas con sus incidentes.

#### 4.2.3.7. Services Documentation Evidence for Sprint Review

En el Sprint 3 no se agregaron endpoints: la app Flutter consume los mismos que la app Android. Para el flujo completo usa `POST /auth/sign-up` y `POST /auth/sign-in` (registro e inicio de sesión), `GET`, `POST`, `PUT` y `DELETE` de `/zones` (CRUD de zonas) y `GET`, `POST`, `PATCH` y `DELETE` de `/sensors` (CRUD de sensores). Los datos reales se cargaron con el script `scripts/seed_demo_data.py` del repositorio Backend, que usa estos mismos endpoints y no duplica registros si se ejecuta más de una vez.

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

| Producto | Plataforma | URL | Estado |
|:--|:--|:--|:--|
| Landing Page | Netlify | https://smartgas-landingpage.netlify.app/ | Desplegado |
| Web Services | Render (Docker) + PostgreSQL | https://backend-rxmh.onrender.com/swagger/index.html | Desplegado |
| App Android | Firebase App Distribution | Proyecto `smartgas-fire`, app `com.smartgas_frontend` | Distribuida al grupo `docentes` |
| App Flutter | Firebase App Distribution | Proyecto `smartgas-fire`, app `com.smartgas.smartgas_flutter` | Distribuida al grupo `docentes` |

1. **Firebase App Distribution.** Se creó el proyecto `smartgas-fire` en Firebase, se registraron las dos apps Android y se creó el grupo de verificadores `docentes`, que incluye al docente del curso.
2. **Compilación.** Los workflows `android-apk.yml` y `flutter-apk.yml` compilan el APK en cada push. Al integrar en `main` incluyen un paso que publica la versión en Firebase App Distribution cuando el repositorio tiene configurados los secrets `FIREBASE_APP_ID` y `FIREBASE_SERVICE_ACCOUNT`; mientras tanto, el APK del artifact se sube desde la consola de Firebase.

#### 4.2.3.9. Team Collaboration Insights during Sprint

Para el TF la app Flutter se repartió en cuatro partes sin archivos compartidos: Franco Rioja almacenamiento local, cuenta y términos; Yeira Huaman registro por segmento; Diego Guevara CRUD de zonas; y Gabriel Espinar CRUD de sensores con lectura de QR. David Vivar preparó la base del proyecto, la compilación automática y la distribución, y agregó los términos en la app Android. Cada parte se subió desde la cuenta de su responsable y se integró en `develop` mediante pull request.

<div align="center">
  <img alt="Commits por integrante en los cinco repositorios" src="assets/98-Insights_TF.png" />
</div>

| Integrante | GitHub | Frontend | Frontend-Flutter | Backend | Landing-Page | SmartGas-Report | Total |
|:--|:--|:--:|:--:|:--:|:--:|:--:|:--:|
| Espinar Martínez, Gabriel Ferran | zzZero14 | 2 | 1 | 0 | 1 | 20 | 24 |
| Guevara Serrano, Diego Ismael | Digetto | 2 | 1 | 0 | 2 | 8 | 13 |
| Huaman Olivos, Yeira Shari | YeiShari | 5 | 3 | 0 | 3 | 6 | 17 |
| Rioja Nuñez, Franco Diego | FrancoDiegoR | 1 | 1 | 0 | 4 | 12 | 18 |
| Vivar Cesar, David Ignacio | DarkBeider20 | 13 | 5 | 4 | 2 | 5 | 29 |
| **Total** | | **23** | **11** | **4** | **12** | **51** | **101** |

*Fuente: commits sin merges de la rama `main` de cada repositorio, al 1 de diciembre de 2026. En Backend solo se cuentan los commits desde el 7 de octubre, porque el historial anterior corresponde a Aplicaciones Web.*

Los cinco integrantes tienen commits en las dos apps móviles, en el landing page y en el informe. El trabajo de backend y de despliegue se concentró en David Vivar, líder de Web Services, y el del informe en Gabriel Espinar y Franco Rioja.

## 4.3. Validation Interviews

Las entrevistas de validación se realizarán con la versión de la app distribuida en el Sprint 2, con usuarios de ambos segmentos, y combinarán la observación de tareas con la evaluación según heurísticas. En el TB1 se presenta su diseño y una evaluación heurística interna del prototipo realizada por el equipo.

### 4.3.1. Diseño de Entrevistas

**Objetivo.** Validar si los usuarios comprenden el estado de su cocina, la respuesta guiada ante una alerta y el registro de sensores, a partir de una demostración de la app, y recoger su disposición a usarla y pagar por ella.

**Participantes.** Dos por segmento: Omar Rivera y Renzo Villafuerte (familias), y Kevin Torres y Raí Beizaga (restaurantes). Raí también participó en las entrevistas iniciales.

**Estructura de la sesión**

Cada entrevista se realizó en tres partes: (1) preguntas de contexto sobre el entrevistado y la seguridad de su cocina, (2) demostración guiada de la app por el entrevistador y (3) preguntas sobre su apreciación. La demostración fue la misma para ambos segmentos.

| Flujo mostrado en la demostración | User flow asociado |
|:--|:--|
| Inicio de sesión y estado general de la cocina | User Flow 1 |
| Alerta crítica simulada: notificación, guía de respuesta y llamada al contacto | User Flow 2 |
| Registro de un sensor escaneando su QR | User Flow 3 |
| Historial de incidentes y resolución de un incidente | User Flow 4 |
| Configuración de umbrales e idioma | User Flow 5 |

**Preguntas de contexto (parte 1)**

| Familias | Restaurantes |
|:--|:--|
| ¿Me dice su nombre, edad y en qué distrito vive? | ¿Me dice su nombre, edad y en qué distrito trabaja? |
| ¿A qué se dedica? | ¿A qué se dedica y qué cargo tiene? |
| ¿Con cuántas personas vive y quién cocina normalmente? | ¿Cuántas personas trabajan en cocina y en qué horario? |
| ¿Qué gas usa: balón o gas natural? | ¿Qué equipos usan gas y dónde guardan los balones? |
| ¿Alguna vez tuvo una fuga o un susto con el gas? | ¿Han tenido algún incidente con el gas o con calor excesivo? |
| ¿Cómo revisa hoy que la cocina esté segura cuando sale de casa? | ¿Cómo controlan hoy la seguridad de la cocina? |
| — | ¿Qué pasa si ocurre algo cuando usted no está en el local? |

**Preguntas de apreciación (parte 3)**

Para ambos segmentos:

1. ¿Qué fue lo que más le llamó la atención de la app?
2. Si le llegara esa alerta, ¿sabría qué hacer? ¿Qué le faltaría?
3. Del 1 al 5, ¿qué tan fácil le parece agregar un sensor con el QR?
4. ¿Qué necesitaría para confiar en las alertas?
5. ¿Cuánto pagaría al mes y qué plan elegiría?
6. ¿Lo recomendaría a un familiar o a otro negocio? ¿Por qué?

Solo familias:

7. ¿Entendió fácilmente si la cocina estaba segura o no?
8. ¿Hay algo que no usaría o que le parezca complicado?

Solo restaurantes:

7. ¿Le serviría separar el local en zonas como cocina y almacén?
8. ¿Le sería útil el historial y exportarlo?

### 4.3.2. Registro de Entrevistas

Las entrevistas de validación se realizaron en el Sprint 2 (AV2) con el formato de la sección 2.2.2. Cada sesión se grabó en tres partes: la presentación del entrevistado y su contexto, una demostración guiada de la app (inicio de sesión, estado de la cocina, alerta crítica simulada, incidente, historial, registro por QR y ajustes) y las preguntas sobre su apreciación.

##### Segmento objetivo #1 Familias y Propietarios de Viviendas

#### Entrevista 1:

![Entrevista validación 1](./assets/validacion-entrevista1.png)

- **Nombres y apellidos:** Omar Rivera
- **Edad:** 26
- **Distrito:** La Victoria
- **Inicio:** 0:00
- **Duración:** 8:31
- **URL:** [entrevista](https://drive.google.com/file/d/1w1PtoD81jJq55DU9XKlIVaMKMc96KQ5p/view?usp=sharing)
- **Resumen:** Omar, de 26 años, trabaja como cocinero y usa gas a diario. Tras ver la demostración, destacó que la app avise al celular aunque no esté en la cocina y que el estado se entienda por colores. Indicó que, ante la alerta, sabría qué hacer gracias a los pasos que muestra la app, y calificó como fácil el registro de sensores por QR. Para confiar en las alertas pidió saber que el sensor sigue funcionando y tiene batería, y sugirió que la alerta también llegue a otra persona de confianza.

#### Entrevista 2:

![Entrevista validación 3](./assets/validacion-entrevista3.png)

- **Nombres y apellidos:** Renzo Villafuerte
- **Edad:** 20
- **Distrito:** Santiago de Surco
- **Inicio:** 0:00
- **Duración:** 8:36
- **URL:** [entrevista](https://drive.google.com/file/d/1ek51LyBYZAocb7uXTT6HPssdgy-LMmBR/view?usp=sharing)
- **Resumen:** Renzo, de 20 años, es estudiante de Ingeniería de Software en la UPC y vive en Santiago de Surco con su familia, donde cocinan con balón de gas. Recordó un susto por una hornilla mal cerrada y señaló que hoy solo revisan las perillas y la llave del balón antes de salir, sin forma de saber qué pasa después. Tras ver la demostración, destacó que la app avise al celular aunque no esté en casa y que el estado se entienda rápido por los colores. Indicó que sabría qué hacer ante la alerta gracias a los pasos, aunque pidió que también llegue a sus padres. Calificó el registro por QR con 5 de 5, pidió ver la batería y la conexión del sensor para confiar en las alertas, consideró que el historial es poco útil en un hogar y eligió el plan Básico de S/ 30.

##### Segmento objetivo #2 Administradores y Chefs de Restaurantes

#### Entrevista 1:

![Entrevista validación 2](./assets/validacion-entrevista2.png)

- **Nombres y apellidos:** Kevin Torres
- **Edad:** 34
- **Distrito:** Surquillo
- **Inicio:** 0:00
- **Duración:** 10:56
- **URL:** [entrevista](https://drive.google.com/file/d/1Dpluux3DtNrfDMyzvRR0W2mU27yRkGs0/view?usp=sharing)
- **Resumen:** Kevin, de 34 años, administra una pollería en Surquillo, donde la cocina y el almacén de balones se revisan solo al abrir y al cerrar. Tras ver la demostración, valoró poder ver todas las zonas en una pantalla e identificar cuál tiene problemas, sobre todo el almacén. Señaló que sabría qué hacer ante la alerta, aunque pidió que llegue a todo el equipo de cocina. Calificó el registro por QR con 4 de 5, consideró útil el historial exportable como respaldo ante inspecciones y eligió el plan Profesional.

#### Entrevista 2:

![Entrevista validación 2](./assets/etrvistaValidacion-segmento2.png)

- **Nombres y apellidos:** Raí Beizaga
- **Edad:** 21
- **Distrito:** Jesús María
- **Inicio:** 0:00
- **Duración:** 9:58
- **URL:** [entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202310436_upc_edu_pe/IQBc7MPqn7YET7UVZPSD-ppAAR0gf--h6A07P6YLtyJ60Rw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=QRtwuI)
- **Resumen:** Raí, de 21 años, trabaja como ayudante de cocina en el restaurante Terminal Pesquero en Jesús María, donde la cocina y el almacén de balones se revisan de forma manual y fuera de horario dependen de los vecinos o el vigilante ante cualquier fuga. Tras ver la demostración, valoró la claridad de la pantalla principal, las instrucciones ante alertas críticas y poder separar el local entre cocina y almacén. Señaló que sabría qué hacer ante la alerta, aunque pidió agregar una confirmación antes de marcarla como falsa alarma para evitar errores por los nervios, además de mostrar lecturas en tiempo real, estado de batería y respaldo sin internet. Calificó el registro por QR con 5 de 5, consideró útil el historial exportable para inspecciones de Defensa Civil y estimó que el dueño pagaría entre S/ 50 y S/ 80 al mes por un plan intermedio.

### 4.3.3. Evaluaciones según heurísticas

Como paso previo a las entrevistas con usuarios, el equipo realizó una evaluación heurística interna de los mock-ups y del prototipo de la app, según el formato del Anexo E del enunciado.

| | |
|:--|:--|
| **CARRERA** | Ingeniería de Software |
| **CURSO** | 1ACC0238 Aplicaciones para Dispositivos Móviles |
| **NRC** | 4949 |
| **PROFESORES** | Quevedo Velasco, David Gerardo |
| **AUDITOR** | FireSecure (evaluación interna) |
| **CLIENTE(S)** | Integrantes de FireSecure en el rol de usuarios de ambos segmentos |

**SITE o APP A EVALUAR:** SmartGas (prototipo de la app Android, Sprint 1).

**TAREAS A EVALUAR.** El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. Inicio de sesión de un usuario registrado.
2. Revisión del estado general y del estado de cada zona.
3. Respuesta a una alerta crítica.
4. Registro de un sensor mediante QR.
5. Consulta y filtrado del historial de incidentes.
6. Configuración de umbrales.

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Cambio de plan.
2. Uso de la app en iOS.
3. Reporte de seguridad.

**ESCALA DE SEVERIDAD**

| Nivel | Descripción |
|:--:|:--|
| 1 | Problema superficial: puede ser fácilmente superado por el usuario y ocurre con muy poca frecuencia. No necesita arreglarse a menos que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir con algo más de frecuencia o es un poco más difícil de superar. Se le debería asignar una prioridad baja para el siguiente release. |
| 3 | Problema mayor: ocurre con frecuencia o los usuarios no son capaces de resolverlo. Es importante corregirlo y se le debe asignar una prioridad alta. |
| 4 | Problema muy grave: impide al usuario continuar con el uso de la herramienta. Es imperativo corregirlo antes del lanzamiento. |

**TABLA RESUMEN**

| # | Problema | Escala de severidad | Heurística o principio violado |
|:--:|:--|:--:|:--|
| 1 | La acción «Mark as false alarm» está cerca de las acciones de emergencia y no pide confirmación. | 3 | Usability: Prevención de errores |
| 2 | La pantalla de escaneo QR no ofrece un acceso directo al ingreso manual del código. | 2 | Usability: Libertad y control del usuario |
| 3 | Los sliders de umbrales no permiten ingresar el valor exacto, lo que dificulta su uso con lectores de pantalla o con poca precisión motriz. | 2 | Inclusive Design: Ofrece opciones |
| 4 | La barra de nivel de gas de cada zona muestra «limit 50» sin unidad de medida. | 1 | Usability: Consistencia y estándares |
| 5 | El historial no indica qué filtros están activos cuando se vuelve a la pantalla. | 2 | Information Architecture: Is it findable? |

**DESCRIPCIÓN DE PROBLEMAS**

**Problema 1: la acción «Mark as false alarm» no pide confirmación.**<br>
Severidad: 3. Heurística violada: Usability · Prevención de errores.<br>
Problema: en el detalle de la alerta, el usuario puede descartar una fuga real con un toque accidental, en un momento de estrés.<br>
Recomendación: solicitar una confirmación con un diálogo que repita el valor medido y ubicar la acción al final de la pantalla, separada de las acciones de emergencia.

<div align="center">
  <img alt="Alert detail" src="assets/74-App_Mockup_AlertDetail.png" width="220" />
</div>

**Problema 2: no hay acceso directo al ingreso manual desde el escáner.**<br>
Severidad: 2. Heurística violada: Usability · Libertad y control del usuario.<br>
Problema: si el QR está dañado, el usuario debe cerrar el escáner para volver al formulario.<br>
Recomendación: agregar la acción «Enter code manually» en la parte inferior del escáner.

<div align="center">
  <img alt="Scan sensor QR" src="assets/71-App_Mockup_ScanSensorQR.png" width="220" />
</div>

**Problema 3: los umbrales solo se ajustan con sliders.**<br>
Severidad: 2. Heurística violada: Inclusive Design · Ofrece opciones.<br>
Problema: con un slider es difícil fijar un valor exacto y TalkBack solo permite cambiarlo por pasos.<br>
Recomendación: acompañar cada slider de un campo numérico editable y configurar los pasos del slider de 5 en 5.

<div align="center">
  <img alt="Settings" src="assets/77-App_Mockup_Settings.png" width="220" />
</div>

**Problema 4: el límite de gas aparece sin unidad.**<br>
Severidad: 1. Heurística violada: Usability · Consistencia y estándares.<br>
Problema: en la lista de zonas se muestra «limit 50», mientras que en el resto de la app se usa «%LEL».<br>
Recomendación: mostrar «limit 50 %LEL» en todas las vistas.

**Problema 5: los filtros activos del historial no son visibles.**<br>
Severidad: 2. Heurística violada: Information Architecture · Is it findable?<br>
Problema: al volver al historial, el usuario no sabe si la lista está filtrada.<br>
Recomendación: mostrar los filtros aplicados como chips seleccionados con la opción «Clear filters».

Los cinco problemas se registraron como tareas en el Sprint Backlog 2.


# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

1. **Sobre el Problem Statement.** Las entrevistas confirmaron el problema planteado: el 100 % de las familias y de los restaurantes entrevistados supervisa su cocina de forma manual y no tiene forma de saber qué ocurre cuando no está presente. La reformulación del Problem Statement con la plantilla *Brand new initiative*, en un único enunciado para ambos segmentos, permitió fijar métricas de éxito observables, como confirmar el 80 % de las alertas críticas en menos de 2 minutos.
2. **Sobre las assumptions.** Se confirmaron, con la evidencia disponible, las suposiciones de usuario: el celular es el canal principal (UA1) y la alerta inmediata es la necesidad más valorada (67 % en hogares y 100 % en restaurantes). Las suposiciones de negocio, en particular la disposición a pagar una suscripción (BA1) y la migración entre planes (BOA2), aún no se validan y se medirán en las entrevistas de validación.
3. **Sobre las hipótesis.** Las hipótesis H1 (dashboard) y H2 (alertas push con guía) guiaron la priorización del Product Backlog: las historias que las sustentan ocupan los primeros lugares y se implementan en los Sprints 1 y 2. Su validación cuantitativa se hará con la versión distribuida mediante Firebase App Distribution.
4. **Sobre el diseño de la solución.** El enfoque Domain-Driven Design permitió reutilizar los web services de Aplicaciones Web, cuyos bounded contexts se ajustaron tras contrastarlos con el código: se incorporó Payment Management y las integraciones externas se modelaron como Anti-Corruption Layers. El C4 Model documenta ahora los cinco productos de la solución, incluidas las dos aplicaciones móviles.
5. **Sobre la experiencia móvil.** Los wireflows, user flows y mock-ups muestran que los flujos críticos se completan en pocos pasos: la respuesta a una alerta requiere dos interacciones desde la notificación. La evaluación heurística interna identificó cinco problemas, el más grave relacionado con la prevención de errores al marcar una falsa alarma, que se corregirán en el Sprint 2.

6. **Sobre la implementación.** SmartGas pasó de pantallas sobre datos simulados a un producto conectado de punta a punta: landing page, web services con PostgreSQL, una app Android para el segmento hogar y una app Flutter para el segmento restaurante, ambas sobre la misma API y distribuidas con Firebase App Distribution. Organizar el código por bounded contexts permitió construir la segunda app reutilizando el mismo modelo del dominio.
7. **Sobre el trabajo en equipo.** Repartir el trabajo por bounded context en el Sprint 2, y la app Flutter en partes sin archivos compartidos en el Sprint 3, permitió que los cinco integrantes contribuyeran a las dos apps desde sus propias cuentas e integraran su trabajo mediante pull requests revisados.

### Recomendaciones y próximos pasos (roadmap)

- **Sprint 2 (AV2), completado:** app Android conectada a los web services, CRUD de zonas y sensores, landing page actualizado y app Flutter al 30 %.
- **Sprint 3 (TF), completado:** app Flutter para el segmento restaurante con registro, CRUD, cámara y datos sin conexión; términos y condiciones en ambas apps; datos reales y distribución con Firebase App Distribution.
- **Siguientes pasos:** notificaciones push con Firebase Cloud Messaging en ambas apps, integración con sensores físicos y publicación en Google Play.
- **Después del curso:** evaluar la integración con actuadores (válvulas y extractores), SMS como canal de respaldo para el plan Corporate, el panel multi-local para cadenas de restaurantes y la autenticación con JWT y doble factor.

## Video About-the-Team

El video About-the-Team presenta al equipo de FireSecure y el proceso de trabajo seguido para construir SmartGas. Cada integrante cuenta ante cámara las actividades que realizó, los conocimientos nuevos que tuvo que adquirir y aplicar, y cómo contribuyeron al logro del Student Outcome.

![Video About-the-Team](./assets/video-about-the-team.png)

| Elemento | Detalle |
|:--|:--|
| Nomenclatura | `upc-pre-202620-1acc0238-4949-firesecure-about-the-team-tb2.mp4` |
| Duración | 5 minutos |
| Entrega | AV2 (primera versión) y TB2 (versión final) |
| URL | [About-the-Team](https://drive.google.com/drive/folders/1x8SksBAPJA5PsVpUFmCmuII6IFTFwRbO) |

## Video About-the-Product

El video About-the-Product presenta el problema, la propuesta de valor de SmartGas, escenas de la app en uso y testimonios de usuarios de las entrevistas de validación. Está dirigido a los visitantes del landing page, donde se encuentra incrustado.

![Video About-the-Product](./assets/video-about-the-product.jpeg)

- **URL YouTube:** [About-the-Product](https://youtu.be/HNtpWftAqME)

## Video App Validation

El video App Validation presenta las sesiones de prueba con usuarios de ambos segmentos sobre la versión distribuida mediante Firebase App Distribution, a partir de las entrevistas de validación de la sección 4.3.

# Glosario

| Término | Definición |
|:--|:--|
| ACL (Anti-Corruption Layer) | Capa que traduce el modelo de un sistema externo al modelo propio para no contaminar el dominio. |
| Aggregate Root | Entidad principal de un agregado de DDD; es el único punto de acceso para modificarlo. |
| API (Application Programming Interface) | Conjunto de operaciones que un sistema expone para que otros lo usen. |
| APK | Formato de paquete de instalación de las apps Android. |
| ASO (App Store Optimization) | Optimización de la ficha de una app en las tiendas para mejorar su visibilidad. |
| Bounded Context | Límite dentro del cual un modelo de dominio y su lenguaje son consistentes. |
| C4 Model | Modelo de Simon Brown para representar la arquitectura en cuatro niveles: contexto, contenedores, componentes y código. |
| Conventional Commits | Convención para redactar mensajes de commit con un tipo y una descripción estandarizados. |
| DDD (Domain-Driven Design) | Enfoque de diseño de software centrado en el dominio del negocio y su lenguaje. |
| DTO (Data Transfer Object) | Objeto que transporta datos entre capas o sistemas, sin lógica de negocio. |
| EF Core | Entity Framework Core, mapeador objeto-relacional de .NET. |
| EventStorming | Técnica colaborativa para explorar un dominio a partir de sus eventos. |
| FCM (Firebase Cloud Messaging) | Servicio de Google para enviar notificaciones push. |
| Gherkin | Lenguaje estructurado (Given-When-Then) para escribir criterios de aceptación y pruebas BDD. |
| GitFlow | Modelo de ramificación con ramas main, develop, feature, release y hotfix. |
| i18n / a11y | Abreviaturas de internacionalización (*internationalization*) y accesibilidad (*accessibility*). |
| IoT (Internet of Things) | Dispositivos físicos conectados que envían datos por la red. |
| Jetpack Compose | Toolkit declarativo de Android para construir interfaces en Kotlin. |
| Lean UX | Enfoque de diseño que formula hipótesis y las valida rápidamente con usuarios. |
| Material Design 3 | Sistema de diseño de Google usado en la app. |
| ML Kit | Conjunto de SDK de aprendizaje automático de Google que se ejecutan en el dispositivo. |
| OpenAPI / Swagger | Especificación y herramienta para documentar APIs REST. |
| Push notification | Mensaje que el servidor envía al dispositivo aunque la app esté cerrada. |
| RESTful API | API que sigue el estilo arquitectónico REST sobre HTTP. |
| Room | Biblioteca de persistencia local de Android sobre SQLite. |
| Semantic Versioning | Esquema de versiones MAJOR.MINOR.PATCH. |
| Spike | Historia de investigación con tiempo limitado para reducir incertidumbre técnica. |
| Sprint | Iteración de duración fija en Scrum en la que se entrega un incremento. |
| Story Points | Unidad relativa para estimar el esfuerzo de una historia. |
| UX / UI | Experiencia de usuario e interfaz de usuario. |
| Wireflow | Diagrama que combina wireframes con las interacciones que conectan las pantallas. |

# Bibliografía

Las referencias se organizan según las categorías del Anexo G del enunciado. Los cuatro artículos académicos requeridos, publicados en revistas Q1 o Q2 en 2024 o 2025, se identifican con (★).

**Dominio de negocio**

- (★) Abdullahi, U. I., Zhang, W., Cao, Y., & Irankunda, G. (2025). Integrating IoT technology for fire risk monitoring and assessment in residential building design. *Buildings, 15*(8), Artículo 1346. https://doi.org/10.3390/buildings15081346
- Android Authority. (2025, 28 de marzo). *Google is retiring the Nest Protect*. https://androidauthority.com/nest-protect-retired-3539328
- Andina. (2025, 7 de junio). *Más de 7 millones de hogares cocinan con GLP y 650,000 vehículos lo usan como combustible*. https://andina.pe/agencia/noticia-mas-7-millones-hogares-cocinan-glp-y-650000-vehiculos-usan-como-combustible-1032628.aspx
- Gestión. (2024a, 18 de diciembre). *Bomberos atendieron 30 incendios al día este 2024: ¿cómo evitar siniestros en esta época del año?* https://gestion.pe/peru/bomberos-atendieron-30-incendios-al-dia-este-2024-como-evitar-siniestros-en-esta-epoca-del-ano-noticia/
- Gestión. (2024b, 26 de diciembre). *INEI: 88.6% de hogares peruanos cocinan con gas*. https://gestion.pe/economia/inei-886-de-hogares-peruanos-cocinan-con-gas-enaho-noticia/
- (★) Landi, E., Parri, L., Baldo, D., Parrino, S., Vatansever, T., Fort, A., Mugnaini, M., & Vignoli, V. (2025). Reliability and performance evaluation of IoT-based gas leakage detection systems for residential environments. *Electronics, 14*(19), Artículo 3798. https://doi.org/10.3390/electronics14193798
- Perú Retail. (2025, 26 de mayo). *INEI: actividad de restaurantes en Perú aumentó 1.34% en marzo de 2025*. https://www.peru-retail.com/?p=372889

**Métodos, técnicas y approaches de ingeniería de software**

- Brown, S. (s. f.). *The C4 model for visualising software architecture*. https://c4model.com
- Conventional Commits. (s. f.). *Conventional Commits 1.0.0*. https://www.conventionalcommits.org/en/v1.0.0/
- Driessen, V. (2010, 5 de enero). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/
- Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.
- Gothelf, J., & Seiden, J. (2021). *Lean UX: Designing great products with agile teams* (3.ª ed.). O'Reilly Media.
- (★) Mahmud, T., Che, M., Ngu, A., & Yang, G. (2025). Why Android app testing falls short: Empirical insights from open-source projects and a practitioner survey. *Empirical Software Engineering, 30*(6). https://doi.org/10.1007/s10664-025-10726-x
- Moran, K. (2016, 17 de julio). *The four dimensions of tone of voice*. Nielsen Norman Group. https://www.nngroup.com/articles/tone-of-voice-dimensions/
- Preston-Werner, T. (s. f.). *Semantic Versioning 2.0.0*. https://semver.org
- (★) Rua, R., & Saraiva, J. (2024). A large-scale empirical study on mobile performance: Energy, run-time and memory. *Empirical Software Engineering, 29*(1), Artículo 31. https://doi.org/10.1007/s10664-023-10391-y
- Schwaber, K., & Sutherland, J. (2020). *The Scrum guide*. https://scrumguides.org
- Vernon, V. (2016). *Domain-driven design distilled*. Addison-Wesley.
- W3C. (2018). *Web Content Accessibility Guidelines (WCAG) 2.1*. https://www.w3.org/TR/WCAG21/

**Lenguajes, frameworks y herramientas**

- Android Developers. (s. f.-a). *Core app quality guidelines*. https://developer.android.com/docs/quality-guidelines/core-app-quality
- Android Developers. (s. f.-b). *Guide to app architecture*. https://developer.android.com/topic/architecture
- Android Developers. (s. f.-c). *Jetpack Compose tutorial*. https://developer.android.com/jetpack/compose/tutorial
- Bailey, T., & Biessek, A. (2026). *Flutter for beginners* (4.ª ed.). Packt Publishing.
- Firebase. (s. f.-a). *Firebase App Distribution*. https://firebase.google.com/docs/app-distribution
- Firebase. (s. f.-b). *Firebase Cloud Messaging*. https://firebase.google.com/docs/cloud-messaging
- Forrester, A., Boudjnah, E., Dumbravan, A., & Tigcal, J. (2025). *How to build Android applications with Kotlin* (3.ª ed.). Packt Publishing.
- Google. (s. f.). *Barcode scanning · ML Kit*. https://developers.google.com/ml-kit/vision/barcode-scanning
- Künneth, T. (2023). *Android UI development with Jetpack Compose* (2.ª ed.). Packt Publishing.
- Microsoft. (s. f.-a). *ASP.NET Core documentation*. https://learn.microsoft.com/aspnet/core
- Microsoft. (s. f.-b). *C# coding conventions*. https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions
- Open-Meteo. (s. f.). *Weather forecast API*. https://open-meteo.com/en/docs
- Structurizr. (s. f.). *Structurizr DSL*. https://docs.structurizr.com/dsl

**Ética profesional**

- ACM & IEEE Computer Society. (1999). *Software engineering code of ethics and professional practice*. https://www.acm.org/code-of-ethics/software-engineering-code
- Colegio de Ingenieros del Perú. (2018). *Código de ética del CIP*. https://www.cip.org.pe/publicaciones/reglamentosCNCD2018/codigo_de_etica_del_cip.pdf

# Anexos

## Anexo A. Videos

| Video | Entrega | Enlace |
|:--|:--|:--|
| Entrevistas de needfinding | AV1 | Enlaces individuales de OneDrive en la sección 2.2.2 |
| Entrevistas de validación | AV2 | Enlaces individuales en la sección 4.3.2 |
| About-the-Product | TB2 | [YouTube](https://youtu.be/HNtpWftAqME) |
| About-the-Team | TB2 | [Google Drive](https://drive.google.com/drive/folders/1x8SksBAPJA5PsVpUFmCmuII6IFTFwRbO) |

## Anexo B. Términos y condiciones de SmartGas

Última actualización: 5 de octubre de 2026. Estos términos se muestran en el pie de página del landing page y deben aceptarse al crear una cuenta en la app.

1. **Objeto del servicio.** SmartGas, de FireSecure, es un servicio de monitoreo que muestra lecturas de gas y temperatura de sensores compatibles y envía alertas al usuario. SmartGas es una herramienta de apoyo para la prevención; no reemplaza a los detectores certificados, a las inspecciones técnicas ni a los servicios de emergencia. Ante una emergencia, el usuario debe llamar a los Bomberos (116).
2. **Cuenta del usuario.** El usuario es responsable de la veracidad de sus datos, de la confidencialidad de su contraseña y de mantener actualizado su contacto de emergencia.
3. **Funcionamiento de las alertas.** La entrega de las alertas depende de la conexión a internet del sensor y del dispositivo, del estado de la batería del sensor y de que el usuario mantenga activas las notificaciones. FireSecure informará con transparencia cualquier interrupción del servicio.
4. **Datos personales.** FireSecure recopila solo los datos necesarios para prestar el servicio (correo, nombre, teléfono, distrito, lecturas, incidentes y token del dispositivo), los trata conforme a la Ley N.º 29733, Ley de Protección de Datos Personales del Perú, no los vende a terceros y los comparte únicamente con los proveedores necesarios para operar (alojamiento en la nube y notificaciones push). El usuario puede solicitar el acceso, la rectificación o la eliminación de sus datos escribiendo a privacidad@firesecure.pe.
5. **Cámara y permisos.** La cámara se usa solo para leer el código QR de los sensores; las imágenes se procesan en el dispositivo y no se almacenan ni se envían.
6. **Planes y pagos.** Los precios de los planes se expresan en soles e incluyen impuestos. El usuario puede cambiar de plan o cancelar su suscripción en cualquier momento; la cancelación surte efecto al final del periodo pagado.
7. **Responsabilidad profesional.** FireSecure desarrolla SmartGas siguiendo el *Software Engineering Code of Ethics and Professional Practice* de ACM/IEEE-CS y el Código de Ética del Colegio de Ingenieros del Perú: prioriza la seguridad y el bienestar del público, comunica las limitaciones del producto y no diseña la app para fomentar un uso compulsivo.
8. **Modificaciones.** FireSecure notificará en la app cualquier cambio en estos términos con al menos 15 días de anticipación.

## Anexo C. Fuentes de los diagramas

Las fuentes de los diagramas y los archivos de diseño se entregan en el archivo *Final Project Artifacts* (`upc-pre-202620-1acc0238-4949-firesecure-artifacts-tb2.zip`):

| Carpeta | Contenido |
|:--|:--|
| `01-ux-research/` | User Personas, User Journey Maps, Empathy Maps, Impact Maps y Lean UX Canvas. |
| `02-strategic-ddd-architecture/` | Big Picture EventStorming, Candidate Context Discovery, Domain Message Flows, Bounded Context Canvases, Context Map y diagramas C4 de contexto, contenedores y despliegue. |
| `03-tactical-ddd/` | Diagramas de componentes, de clases y de base de datos por bounded context, en Mermaid (`.mmd`) y en imagen (`.png`). |
| `04-ux-ui-design/` | Guía de estilos, wireframes, wireflows, user flows, mock-ups del landing page y de la app, y prototipo en Figma. |
| `05-project-management/` | Boards de Trello de los Sprints 1, 2 y 3. |
| `06-implementation-evidence/` | Documentación de Swagger, despliegues, insights de colaboración, códigos QR de los sensores de demostración y script de datos reales. |
