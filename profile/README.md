# HEXGO – Documentación del Proyecto

Este repositorio organiza el desarrollo de **HEXGO**, un juego multijugador basado en geolocalización y captura de territorios. HEXGO permite a los jugadores conquistar hexágonos sobre un mapa real, competir en clasificaciones globales y por equipos, participar en carreras y interactuar socialmente a través de un feed de actividades y notificaciones. A continuación se describen los componentes principales del proyecto y se proporcionan instrucciones de instalación para los **dos** repositorios de la organización `HEXGO‑Studio` (los cuales son privados y no se encuentran de forma pública): el _backend_ y el _frontend_.

## Tabla de contenidos

1. [Descripción general](#descripción-general)
2. [Estructura del repositorio](#estructura-del-repositorio)
3. [Backend – HEXGO_backend](#backend--hexgo_backend)
   - [Características](#características-del-backend)
   - [Requisitos previos](#requisitos-previos-backend)
   - [Configuración y ejecución](#configuración-y-ejecución-del-backend)
4. [Frontend – HEXGO_frontend](#frontend--hexgo_frontend)
   - [Características](#características-del-frontend)
   - [Requisitos previos](#requisitos-previos-frontend)
   - [Configuración y ejecución](#configuración-y-ejecución-del-frontend)
5. [Arquitectura y flujos de trabajo](#arquitectura-y-flujos-de-trabajo)
6. [Contribución y licencia](#contribución-y-licencia)

## Descripción general

HEXGO es un juego tipo _capture‑the‑flag_ adaptado al mundo real. El mapa del juego se divide en hexágonos de la librería **H3**; cada jugador o equipo puede capturar estos hexágonos al desplazarse físicamente a su ubicación. El sistema premia la actividad con puntos, medallas y puestos en un _ranking_ global, de amigos y de equipos. Además de las mecánicas de territorio, HEXGO incluye:

* **Carreras en tiempo real** – competiciones en las que se registra la distancia recorrida mientras el usuario mantiene la aplicación en primer o segundo plano.
* **Feed social** – un muro de actividades donde se muestran las capturas, logros y carreras de amigos, del equipo y de la comunidad global, con comentarios y notificaciones.
* **Sistema de notificaciones** – avisos push mediante Firebase Messaging y notificaciones locales para eventos importantes (p.ej. pérdida de un territorio, final de racha de capturas, invitaciones de amistad, etc.). El backend ejecuta tareas en segundo plano para detectar inactividad y generar alertas.
* **Gamificación mediante medallas y temporadas** – recopilación de logros, temporadas temporales con reglas específicas y recompensas.
* **Gestión de equipos** – creación y administración de equipos, invitaciones, roles y competición colectiva.

El proyecto se divide en dos repositorios independientes: un **backend** implementado con FastAPI y un **frontend** multiplataforma desarrollado con Flutter.

## Estructura del repositorio

El perfil de GitHub `HEXGO‑Studio` contiene dos repositorios privados. Estos repositorios no son accesibles públicamente; es necesario disponer de permisos concedidos por el equipo para consultarlos.

| Repositorio | Descripción breve | Lenguaje principal |
|-------------|------------------|--------------------|
| `HEXGO_backend` (repositorio privado) | API REST que gestiona la lógica de juego, autenticación, almacenamiento en base de datos, cálculo de zonas H3 y generación de notificaciones | **Python** (FastAPI) |
| `HEXGO_frontend` (repositorio privado) | Aplicación móvil multiplataforma (Android/iOS/web) que consume la API, muestra el mapa hexagonal, rankings, feed social, notificaciones, carreras y opciones de usuario | **Dart** (Flutter) |

En las siguientes secciones se detallan ambas partes por separado.

## Backend – `HEXGO_backend`

### Características del backend

El backend está construido con **FastAPI** y organiza su código en módulos temáticos bajo `src/routers`. Cada módulo expone endpoints REST autenticados mediante JWT para diferentes aspectos del juego:

| Módulo | Funcionalidad principal |
|-------|------------------------|
| **`auth.py`** | Registro de usuarios, verificación de cuentas por correo, inicio de sesión y restauración de contraseñas. Se utiliza hashing con `bcrypt` y JSON Web Tokens para la autenticación. |
| **`usuario.py`** | Gestión de perfiles: obtención de información del usuario, actualización de preferencias (idioma, privacidad, unidades), carga de foto de perfil, recuperación de territorios propios y contadores de notificaciones. |
| **`mapas.py`** | Lógica de hexágonos: almacenamiento de zonas con identificador H3, cálculo de polígonos mediante `shapely` y `h3`, endpoints para crear zonas y recuperar el mapa completo filtrado por propiedad (mías, del equipo, amigos, enemigos). También ofrece colores de cada hexágono en función de la pertenencia al usuario o equipo. |
| **`capturas.py`** | Registro de capturas de hexágonos. Al capturar, el servidor actualiza la propiedad del hexágono, otorga puntos y actualiza rachas de captura. |
| **`ranking.py`** | Endpoints para obtener clasificaciones globales, de amigos y de equipos por periodos (día, semana, mes, temporada) y localización. También devuelve el estado actual del jugador (posición y puntos). |
| **`social.py`** | Gestión del feed social: publicación de actividades, comentarios, notificaciones de amistad, etc. Existen filtros para feed global, de amigos y de equipo. |
| **`carreras.py`** | Creación y gestión de carreras, cálculo de distancias recorridas y ranking de carreras. |
| **`equipo.py`** | Gestión de equipos: creación, invitaciones, aceptación/expulsión de miembros y roles de liderazgo. |
| **`temporadas.py`** | Gestión de temporadas con reglas temporales, recompensas y fechas de inicio/fin. |
| **`background_tasks.py`** | Tareas periódicas ejecutadas con APScheduler para generar notificaciones a usuarios inactivos o con racha de capturas en peligro. |

El archivo `database.py` define la conexión a **PostgreSQL**, intentando primero leer la variable de entorno `INTERNAL_DATABASE_URL` (para despliegues en Render) y, en caso contrario, recurriendo a variables locales (`DB_HOST_LOCAL`, `DB_NAME_LOCAL`, `DB_USER_LOCAL`, `DB_PASS_LOCAL`). No se utiliza un ORM: las consultas se realizan directamente con `psycopg2`.

La raíz de la API (`src/main.py`) instancia la aplicación FastAPI con metadatos (`title="HEXGO API"`, descripción y versión) y monta todos los enrutadores. El endpoint base devuelve un mensaje simple indicando que el servidor funciona.

### Requisitos previos (backend)

- **Python 3.10 o superior**.
- **PostgreSQL** en local o servicio gestionado.
- (Opcional) **Render.com** para despliegue automático; en este caso, se debe configurar la variable de entorno `INTERNAL_DATABASE_URL` y credenciales de servicios externos (p.ej. tokens de Firebase Cloud Messaging para notificaciones push).

### Configuración y ejecución del backend

1. **Clonar el repositorio** (repositorio privado):

   Este proyecto no se distribuye de forma pública. Para clonar debe disponer de acceso otorgado por el equipo de HEXGO y utilizar sus credenciales (token personal o clave SSH). Un ejemplo utilizando HTTPS con token sería:

   ```bash
   git clone https://<usuario>:<token>@github.com/HEXGO-Studio/HEXGO_backend.git
   cd HEXGO_backend
   ```

2. **Crear un entorno virtual** (recomendado) e instalar las dependencias:

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

3. **Configurar variables de entorno**. Cree un archivo `.env` en la raíz y defina las credenciales de la base de datos. Ejemplo:

   ```bash
   # Base de datos local
   DB_HOST_LOCAL=localhost
   DB_NAME_LOCAL=hexgo_db
   DB_USER_LOCAL=hexgo_user
   DB_PASS_LOCAL=contraseña_segura

   # Base de datos gestionada (Render)
   INTERNAL_DATABASE_URL=postgresql://usuario:contraseña@host:puerto/base_datos

   # Variables de correo para verificación (opcional)
   MAIL_USERNAME=tu_correo@gmail.com
   MAIL_PASSWORD=contraseña_correo
   MAIL_FROM=HEXGO
   MAIL_PORT=587
   MAIL_SERVER=smtp.gmail.com
   ```

4. **Inicializar la base de datos**. Cree las tablas necesarias ejecutando los scripts SQL (no incluidos) o utilizando un archivo de migración propio. Actualmente las consultas SQL se encuentran embebidas en los controladores; revise `src/routers/*.py` para el esquema requerido.

5. **Ejecutar el servidor de desarrollo**. Inicie la aplicación con Uvicorn:

   ```bash
   uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
   ```

   El endpoint raíz (`http://localhost:8000/`) mostrará un mensaje simple y la documentación Swagger estará disponible en `/docs`.

6. (Opcional) **Despliegue en Render**. Configure una instancia de FastAPI y establezca la variable `INTERNAL_DATABASE_URL` en la sección de variables de entorno. Render instalará automáticamente las dependencias desde `requirements.txt` y ejecutará `src/main.py`.

## Frontend – `HEXGO_frontend`

### Características del frontend

El frontend es una aplicación **Flutter** que consume la API del backend y ofrece una experiencia rica y gamificada. Entre sus funcionalidades destacan:

* **Pantalla principal con navegación por pestañas** – un _bottom bar_ permite acceder rápidamente al feed, al mapa, a las carreras, al ranking, a las notificaciones y al perfil. Al cargar la pantalla principal se recuperan la foto de perfil y el número de notificaciones no leídas mediante peticiones HTTP al backend.

* **Mapa con hexágonos H3** – se utiliza `flutter_map` y `mapbox` para renderizar el mapa. Un temporizador actualiza cada pocos segundos las zonas y las estadísticas del usuario llamando a los endpoints `/zonas/mapa` y `/ranking/mi-estado`. El usuario puede aplicar filtros (todas las zonas, zonas de mi equipo, mis territorios, amigos, filtros avanzados) y pulsar hexágonos individuales para ver detalles. Se calculan centroides y etiquetados mediante algoritmos geométricos.

* **Ranking** – muestra tablas de clasificación de jugadores, equipos, amigos e históricos. Los usuarios pueden filtrar por ámbito (global o ciudad), periodo (esta semana, mes, temporada) y buscar por nombre. Cuando algunas clasificaciones están bloqueadas, se informa al usuario mediante un diálogo explicativo.

* **Mis territorios** – lista los hexágonos que pertenecen al jugador, mostrando su integridad y fecha de última captura. Se resaltan los territorios en riesgo de perderse y se permite saltar al mapa a partir de un territorio específico.

* **Feed social** – un muro que se actualiza periódicamente donde aparecen las capturas, logros y carreras de usuarios globales, amigos o del equipo. El usuario puede filtrar por tipo de actividad y ver sus estadísticas actuales (puntos y posición en el ranking).

* **Carreras** – seguimiento de carreras en tiempo real. Un servicio en segundo plano (`background_service.dart`) registra la posición del usuario, calcula distancias con `geolocator` y envía actualizaciones para la pantalla de carrera y para la base de datos.

* **Notificaciones** – integración con Firebase Messaging para push notifications y `flutter_local_notifications` para avisos locales. Las notificaciones se gestionan en `notification_service.dart` y se muestran en la pantalla de notificaciones.

* **Gestión de equipos, logros y ajustes** – pantallas adicionales permiten crear y administrar equipos, ver logros y medallas, editar el perfil, cambiar el idioma (español/inglés), las unidades (km/millas), la privacidad y las preferencias de notificaciones. Estas configuraciones se almacenan en `SharedPreferences` y sincronizan con el backend mediante `SettingsService`.

### Requisitos previos (frontend)

- **Flutter 3.10** o superior. Instale el SDK siguiendo la [guía oficial](https://docs.flutter.dev/get-started/install).
- **Android Studio** o **Xcode** para construir aplicaciones nativas o emular dispositivos, así como los SDKs de Android/iOS.
- Una **cuenta de Firebase** para configurar mensajes push. La app utiliza `firebase_core` y `firebase_messaging`; registre la aplicación en Firebase y descargue los archivos de configuración (`google-services.json` para Android y `GoogleService-Info.plist` para iOS).
- (Opcional) Una **clave de Mapbox** si desea reemplazar el token de desarrollo incluido en `map_screen.dart` (`mapboxAccessToken`). El proyecto utiliza el estilo `mapbox/dark-v11` por defecto.

### Configuración y ejecución del frontend

1. **Clonar el repositorio** (repositorio privado):

   De forma análoga al backend, el código del cliente es privado. Asegúrese de disponer de permisos y utilice su token personal o clave SSH para clonar. Por ejemplo:

   ```bash
   git clone https://<usuario>:<token>@github.com/HEXGO-Studio/HEXGO_frontend.git
   cd HEXGO_frontend
   ```

2. **Instalar dependencias de Flutter**:

   ```bash
   flutter pub get
   ```

3. **Configurar servicios externos**:
   
   * **Firebase** – registre el proyecto en [Firebase Console](https://console.firebase.google.com/), añada aplicaciones Android e iOS y coloque los archivos de configuración en las carpetas `android/app` y `ios/Runner` según corresponda. Siga las instrucciones de [firebase_messaging](https://firebase.flutter.dev/docs/messaging/overview/) para completar la integración.
   * **Mapbox (opcional)** – si desea utilizar su propio token, edite la constante `mapboxAccessToken` en `lib/screens/map_screen.dart`.
   * **Enlace con el backend** – la clase `SettingsService` define la URL base de la API (`_prodUrl` y `_devUrl`). En modo desarrollo puede cambiar `isProduction` a `false` para apuntar a `http://10.0.2.2:8000` (Android emulator) o a la URL local de su backend. Ajuste este valor antes de construir la aplicación.

4. **Compilar y ejecutar**:

   * **Android**:

     ```bash
     flutter run -d android
     ```

   * **iOS**:

     ```bash
     flutter run -d ios
     ```

   * **Web** (experimental):

     ```bash
     flutter run -d chrome
     ```

5. **Opciones avanzadas**:

   * Para generar el icono de la aplicación y la pantalla de carga, el proyecto utiliza `flutter_native_splash`. El archivo `pubspec.yaml` define los colores y el logotipo; puede personalizarlos y ejecutar `flutter pub run flutter_native_splash:create` para actualizar la splash screen.
   * Las notificaciones locales se configuran en `notification_service.dart`; revise ese archivo para personalizar sonidos o acciones.

## Arquitectura y flujos de trabajo

El diseño de HEXGO separa claramente la lógica de negocio en el backend y la interfaz de usuario en el frontend. A grandes rasgos:

1. **Autenticación**: el usuario se registra e inicia sesión a través del frontend. El backend genera un token JWT que se almacena en `SharedPreferences` del dispositivo. Este token se envía en el encabezado `Authorization` en todas las peticiones subsecuentes.
2. **Mapa y zonas**: el frontend obtiene la ubicación GPS mediante `geolocator`, consulta `/zonas/mapa` para recibir una lista de hexágonos y su propietario, y los dibuja en el mapa con `flutter_map`. Los usuarios pueden capturar zonas enviando peticiones POST al endpoint de capturas, lo que actualiza la base de datos y genera eventos en el feed.
3. **Ranking y estadísticas**: la aplicación consulta `/ranking/mi-estado` y otros endpoints de ranking para mostrar puntos y posición del jugador. Los filtros de periodo y ámbito se convierten en parámetros de consulta antes de enviar la solicitud.
4. **Feed social y notificaciones**: el feed se actualiza periódicamente con peticiones al endpoint `/social/feed` según los filtros activos. Las notificaciones push se reciben mediante Firebase; las locales se programan en el backend cuando un jugador está inactivo.
5. **Servicios de fondo**: durante una carrera, un servicio permanente registra la ubicación y calcula distancias con un filtro anti–ruido. Los eventos se comunican a la interfaz a través de streams y se guardan en la base de datos.

## Contribución y licencia

1. **Solicitudes de cambio (pull requests)**: al tratarse de repositorios privados, las contribuciones externas están sujetas a aprobación previa. Si desea colaborar, póngase en contacto con el equipo de desarrollo para obtener acceso y discutir sus propuestas. En cualquier caso, mantenga un estilo de código coherente con PEP 8 en Python y con las normas de análisis establecidas en `analysis_options.yaml` en Flutter.
2. **Reportes de errores**: utilice la sección de _issues_ de cada repositorio (accesible únicamente a miembros autorizados) para informar de fallos o proponer nuevas funcionalidades. Incluya pasos claros para reproducir el problema.
3. **Licencia y aviso legal**: en el momento de elaborar este README los repositorios no incluyen un archivo de licencia explícito. HEXGO es una **marca registrada a nivel europeo**, por lo que su uso comercial y la distribución de su código están sujetos a restricciones legales. Para contribuir o reutilizar el código en proyectos propios, póngase en contacto con los propietarios de `HEXGO‑Studio` para acordar los términos de uso y respetar la marca.

---

Este documento proporciona una guía completa para comprender, instalar y ejecutar HEXGO. Recuerda que es un proyecto en evolución; consulta los repositorios oficiales para obtener la información más reciente y participa en la comunidad aportando mejoras y sugerencias.
