<p align="center"><img src="docs/img/banner.svg" alt="Projection Mapping — Spatial Media Engine" width="100%"></p>

<h1 align="center">Projection Mapping</h1>
<p align="center"><b>Calibración geométrica · Control remoto · Proyección multimedia</b><br>Geometric calibration · Remote control · Multimedia projection</p>
<p align="center"><img src="https://img.shields.io/badge/STATUS-DEVELOPMENT-8b5cf6?style=flat-square" alt="Development"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo" alt="Expo"> <img src="https://img.shields.io/badge/Three.js-18181b?style=flat-square&logo=threedotjs" alt="Three.js"> <img src="https://img.shields.io/badge/Socket.IO-18181b?style=flat-square&logo=socketdotio" alt="Socket.IO"></p>
<p align="center"><a href="#project-showcase">Video</a> · <a href="#español">Español</a> · <a href="#english">English</a> · <a href="#ejecución--getting-started">Setup</a> · <a href="#evidencias--evidence">Evidence</a> · <a href="https://github.com/FiniteMusic/Projection_mapping">Source</a></p>

| IPN · ESCOM | DAMN · 2027-1 | Grupo / Group 7CV4 |
| :--- | :--- | :--- |
| **FiniteMusic** | Actividad 6 / Activity 6 | Prototipo / Prototype · 0.1.0 |

## Project Showcase

## 🎬 Demostración del sistema

<p align="center">
  <a href="https://www.youtube.com/watch?v=QZeKMBgnmdM">
    <img
      src="https://img.youtube.com/vi/QZeKMBgnmdM/maxresdefault.jpg"
      alt="Projection Mapping — Official Product Showcase"
      width="850"
    />
  </a>
</p>

<p align="center">
  <strong>Projection Mapping</strong><br>
  Transforma espacios. Controla la proyección.
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=QZeKMBgnmdM">
    <img
      src="https://img.shields.io/badge/Ver_demostración-FF0000?style=for-the-badge&logo=youtube&logoColor=white"
      alt="Ver demostración en YouTube"
    />
  </a>
</p>


**Demostración en YouTube / YouTube demonstration:** pendiente de publicación / pending publication.

El video resumirá la gestión de proyectos, vinculación, calibración 2D, edición 3D y proyección física. / The video will summarize project management, pairing, 2D calibration, 3D editing and physical projection.

## Español

### Propósito

Projection Mapping es un sistema de control audiovisual que permite ajustar contenido multimedia a superficies de proyección desde un dispositivo móvil. Integra un controlador móvil, una API y un reproductor web, evitando que la calibración dependa exclusivamente de la computadora conectada al proyector. El alcance documentado comprende superficies cuadriláteras, biblioteca multimedia y sesiones de proyección sincronizadas.

### Funcionalidades

| Módulo | Alcance documentado |
| :--- | :--- |
| Gestión | Registro, autenticación y administración de proyectos. |
| Multimedia | Carga, consulta, renombrado y eliminación de imágenes y videos; miniaturas mediante FFmpeg. |
| Calibración | Cuatro vértices normalizados TL, TR, BR y BL; cuadrícula, opacidad, visibilidad y orden. |
| Sesiones | Emparejamiento por código de seis dígitos válido cinco minutos; modos Calibración y Proyección. |
| Renderizado | Representación de imágenes y videos en superficies mediante Three.js y WebGL. |
| Desarrollo 3D | El commit de origen incorpora componentes, contratos, rutas y persistencia para objetos 3D. Su funcionamiento integral y proyección física quedan pendientes de evidencia. |

<img src="docs/img/calibration.svg" alt="Diagrama conceptual de calibración de cuatro vértices" width="100%">

Los cambios durante el arrastre se sincronizan por Socket.IO; la persistencia de coordenadas se realiza mediante REST. Las coordenadas normalizadas permiten adaptar la escena a diferentes resoluciones.

### Tecnología y plataformas

<img src="docs/img/architecture.svg" alt="Arquitectura del sistema" width="100%">

| Capa | Tecnologías |
| :--- | :--- |
| Mobile | React Native, Expo, Expo Router, TypeScript |
| Backend | Node.js, Express, Socket.IO, JWT, Argon2 |
| Player | Three.js, WebGL, Vite |
| Persistencia | MariaDB / MySQL |
| Multimedia | Sharp, FFmpeg, FFprobe |
| Contratos | Zod, TypeScript, npm workspaces |

Android y navegador WebGL son plataformas objetivo. El autor reporta el uso de dos teléfonos Android físicos, una estación Windows y un proyector; consulta el entorno documentado abajo. Navegador y versión: pendientes de confirmar. No se afirma compatibilidad con iOS.

### Pruebas y límites

Consulta los [comandos de verificación](#pruebas--testing) y la [matriz de evidencias](#evidencias--evidence). El README de origen documenta imágenes JPG/JPEG, PNG y WebP hasta 20 MiB; video MP4 H.264 hasta 100 MiB, 600 segundos y dimensión máxima de 8192 px por eje. La instalación desde cero requiere revisar la consistencia del esquema SQL con los repositorios actuales. El soporte 3D integral, reproducción progresiva, formatos ampliados, recuperación de sesiones y pruebas de rendimiento requieren validación adicional. Los gráficos de esta ficha son diagramas explicativos, no capturas de ejecución.

### Aportación y créditos

**FiniteMusic — Lead Developer & Software Architect.** El proyecto fue concebido, diseñado e implementado principalmente de manera individual. Mi contribución abarca la arquitectura y el monorepositorio, la aplicación móvil, API REST, comunicación Socket.IO, persistencia, renderizado Three.js, calibración geométrica, módulos 3D, autenticación, administración multimedia, interfaces, contratos compartidos, pruebas y documentación técnica.

Evidencia verificable: [historial de commits](https://github.com/FiniteMusic/Projection_mapping/commits/main/) · [PR #8](https://github.com/FiniteMusic/Projection_mapping/pull/8) · [pull requests](https://github.com/FiniteMusic/Projection_mapping/pulls?q=is%3Apr).

### Equipo, recursos y licencias

<img src="docs/img/hardware.svg" alt="Equipamiento de desarrollo y pruebas" width="100%">

| Equipo | Especificaciones  |
| :--- | :--- |
| Samsung Galaxy A35 5G | Android 17 · One UI 9 |
| Samsung Galaxy S23 | Android 17 · One UI 9 |
| Lenovo LOQ | AMD Ryzen 5 7235HS · RTX 3050 6 GB VRAM · 16 GB DDR5 · Windows 11 Home Single Language 26H2 |
| HY300GT | Proyector multimedia para evaluación física |

Recursos: React Native, Expo, Three.js, WebGL, Node.js, Express, Socket.IO, MariaDB, Sharp, FFmpeg, FFprobe, TypeScript, Zod, Git, GitHub y Vitest. Las dependencias y recursos de terceros conservan sus avisos y licencias respectivos. No se declara una licencia global del proyecto que no esté verificada. Confirmar créditos adicionales y licencias de recursos multimedia antes de publicar.

### Entorno de desarrollo

Consulta la [tabla de versiones verificadas](#entorno--environment) y la evidencia 11. Las versiones de sistemas operativos fueron proporcionadas por el autor; los resultados de ejecución de cada recorrido se documentan por separado.

### Origen y documentación

Repositorio original: [https://github.com/FiniteMusic/Projection_mapping](https://github.com/FiniteMusic/Projection_mapping). Commit de referencia consultado: [`6a1434e12f42`](https://github.com/FiniteMusic/Projection_mapping/commit/6a1434e12f421dc045eb6096a0dfa450979a2e63). Confirmar que coincide con el código finalmente entregado.

- [README original fijado al commit](https://github.com/FiniteMusic/Projection_mapping/blob/6a1434e12f421dc045eb6096a0dfa450979a2e63/README.md)


## English

### Purpose and scope

Projection Mapping is a multimedia projection system designed to calibrate projection surfaces and remotely control their output from a mobile device. Its architecture combines a mobile controller, a backend API and a browser-based player. The documented prototype supports project management, media libraries, four-vertex surfaces, calibration and projection modes, and real-time session synchronization. The source revision also contains 3D object modules; end-to-end 3D projection is not claimed as verified.

### Stack and tested platforms

The mobile controller uses React Native, Expo and TypeScript. Express and Socket.IO provide API and real-time communication; Three.js and Vite provide WebGL rendering. MariaDB/MySQL stores metadata, while media files are stored on the server. Shared contracts use TypeScript and Zod. Android and WebGL browsers are target platforms. The author reports two physical Android devices, a Windows workstation and a multimedia projector. Browser and version remain to be confirmed. See the hardware and runtime profiles below; iOS compatibility is not claimed.

### Build, run and test

Follow the bilingual [setup instructions](#ejecución--getting-started) and [testing commands](#pruebas--testing). The database schema requires review before a clean installation. Actual execution outcomes and screenshots must be added to the evidence section. Supported media and limits are documented in the Spanish section; full 3D operation, progressive playback and broader compatibility remain subject to validation.

### Contributions, credits and origin

**FiniteMusic — Lead Developer & Software Architect.** The project was conceived, designed and implemented primarily as an individual effort. My contributions cover software architecture, monorepo organization, mobile development, REST API, Socket.IO synchronization, persistence, Three.js rendering, geometric calibration, 3D modules, authentication, media management, UI, shared contracts, testing and documentation. See the [commit history](https://github.com/FiniteMusic/Projection_mapping/commits/main/) and [PR #8](https://github.com/FiniteMusic/Projection_mapping/pull/8). Third-party resources retain their respective licenses and copyright notices; no unverified project-wide license is claimed. Confirm any additional credits and media licenses before publication. Source: [Projection_mapping](https://github.com/FiniteMusic/Projection_mapping); reference revision: [`6a1434e12f42`](https://github.com/FiniteMusic/Projection_mapping/commit/6a1434e12f421dc045eb6096a0dfa450979a2e63). See [README for IAS](docs/README-for-IAS.md) and [AI usage](docs/ai-usage.md).

### Equipment, resources and licenses

| Equipment | Author-reported specifications |
| :--- | :--- |
| Samsung Galaxy A35 5G | Android 17 · One UI 9 |
| Samsung Galaxy S23 | Android 17 · One UI 9 |
| Lenovo LOQ | AMD Ryzen 5 7235HS · RTX 3050 6 GB VRAM · 16 GB DDR5 · Windows 11 Home Single Language 26H2 |
| HY300GT | Multimedia projector for physical evaluation |

Software resources: React Native, Expo, Three.js, WebGL, Node.js, Express, Socket.IO, MariaDB, Sharp, FFmpeg, FFprobe, TypeScript, Zod, Git, GitHub and Vitest. See the [verified development environment](#entorno--environment). OS versions are author-reported; runtime versions are supported by terminal output.

## Entorno / Environment

<img src="docs/img/runtime.svg" alt="Verified software runtime" width="100%">

| Tecnología / Technology | Versión / Version |
| :--- | :--- |
| Node.js | 24.15.0 |
| npm | 11.12.1 |
| Expo SDK | 58 |
| Expo package | 58.1.1 |
| Expo CLI | 58.1.23 |
| Expo Router | 58.0.34 |
| Expo GL | 58.0.4 |
| Expo Video | 58.0.14 |
| Expo UI | 58.1.0 |
| Expo Secure Store | 58.0.3 |

```powershell
node --version
npm --version
npx expo --version
npm list expo -w mobile
```

## Ejecución / Getting started

Requisitos / Requirements: Node.js 24.15.0 y npm 11.12.1 (entorno reportado / reported environment; el README de origen recomienda Node.js 22 / upstream README recommends Node.js 22), MariaDB/MySQL, Android with a compatible Expo environment, WebGL browser and local network connectivity.

```bash
git clone https://github.com/FiniteMusic/Projection_mapping.git
cd Projection_mapping
git checkout 6a1434e12f421dc045eb6096a0dfa450979a2e63
npm ci
npm run build:shared
```

Crea / Create database `projection_mapping`. Revisa / Review `packages/server/sql/001_initial_schema.sql` and `002_projection_3d_schema.sql` against the current repositories before importing; these are not asserted to be complete migrations.

<details>
<summary><b>Environment configuration / Configuración local</b></summary>

`packages/server/.env` (example only; use private values):

```dotenv
PORT=3000
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=your_local_user
DB_PASSWORD=your_local_password
DB_NAME=projection_mapping
JWT_ACCESS_SECRET=replace_with_unique_random_secret_at_least_32_chars
JWT_PLAYER_SECRET=replace_with_another_random_secret_at_least_32_chars
```

`apps/mobile/.env.local`:

```dotenv
EXPO_PUBLIC_API_URL=http://192.168.1.100:3000
```

`apps/player/.env.development`:

```dotenv
VITE_SERVER_URL=http://localhost:3000
```

Replace the sample IP with the backend host accessible from the phone. Never commit actual secrets or local configuration. Use the backend LAN address if the player runs on another computer.
</details>

Inicia MariaDB y ejecuta desde tres terminales / Start MariaDB and run in three terminals:

| Terminal | Command |
| :--- | :--- |
| Backend | `npm run dev:server` |
| Web player | `npm run dev:player` |
| Mobile | `npm run dev:mobile` |

Open the Vite URL, follow Expo instructions and check `http://localhost:3000/api/health`.

<img src="docs/img/workflow.svg" alt="Flujo de uso del sistema" width="100%">

Crea un proyecto, carga medios, define superficies, empareja el player con el código temporal, ajusta los vértices, guarda y cambia a modo Proyección. / Create a project, upload media, define surfaces, pair the player, adjust vertices, save and switch to Projection mode.

## Pruebas / Testing

```bash
npm run typecheck
npm run test:shared
npm run test:mobile
npm run verify
```

Los comandos existen en el manifiesto de origen; no se ejecutaron como parte de la generación de esta ficha. / These scripts exist in the source manifest; they were not run while preparing this documentation.

| Test | Expected result | Actual result |
| :--- | :--- | :--- |
| Backend health | HTTP response | Pending |
| Shared contracts | Tests pass | Pending evidence |
| Mobile tests | Tests pass | Pending evidence |
| Pairing | Valid code links player | Pending evidence |
| Calibration | Vertex updates reflected in player | Pending evidence |
| Projection | Assigned media appears | Pending evidence |
| 3D object synchronization | Object changes reflected in player | Pending evidence |

CI: [PENDIENTE / TO COMPLETE: enlace a checks si existen; no se acredita CI sin evidencia].

## Evidencias / Evidence

### 01 · Authentication

<img src="docs/img/1.1-authentication.png" alt="Authentication" width="400">
<img src="docs/img/1.2-authentication.png" alt="Authentication" width="400">

**Inicio de sesión sin credenciales visibles / Sign-in without visible credentials.** Archivos / Files: `docs/img/01-authentication.png` & `docs/img/01-authentication.png`.

### 02 · Project management

<img src="docs/img/02-projects.png" alt="Project management" width="400">


**Listado y selección de proyectos / Project list and selection.** Archivo / File: `docs/img/02-projects.png`. 

### 03 · Media library

<img src="docs/img/03-media-library.png" alt="Media library" width="400">


**Biblioteca de imágenes y videos / Image and video library.** Archivo / File: `docs/img/03-media-library.png`. 

### 04 · Session pairing

<img src="docs/img/4.1-pairing.png" alt="Session pairing" width="400">
<img src="docs/img/4.2-pairing.png" alt="Session pairing" width="400">


**Sesión móvil vinculada al reproductor / Mobile session paired with player.** Archivos / Files: `docs/img/4.1-pairing.png` & `docs/img/4.2-pairing.png`. 

### 05 · 2D calibration

<img src="docs/img/05-calibration-2d.png" alt="2D calibration" width="400">


**Editor con vértices ajustados / Editor with adjusted vertices.** Archivo / File: `docs/img/05-calibration-2d.png`. 

### 06 · 2D projection

<img src="docs/img/06-projection-2d.png" alt="2D projection" width="900">


**Reproductor web mostrando contenido ajustado / Web player showing mapped content.** Archivo / File: `docs/img/06-projection-2d.png`.

### 07 · Physical projection

<img src="docs/img/07-physical-projection.png" alt="Physical projection" width="440">


**Fotografía de proyección real con HY300GT / Actual projection photograph with HY300GT.** Archivo / File: `docs/img/07-physical-projection.png`. 

### 08 · Software tests

<img src="docs/img/8.1-tests.png" alt="Software tests" width="900">
<img src="docs/img/8.2-tests.png" alt="Software tests" width="900">


**Salida completa de pruebas con resultados / Complete test output with results.** Archivos / Files: `docs/img/8.1-tests.png` & `docs/img/8.2-tests.png`.

### 09 · Development environment

<img src="docs/img/9-development-environment.png" alt="Development environment" width="900">

**Versiones Node.js, npm y Expo CLI verificadas / Verified Node.js, npm and Expo CLI versions.** Archivo / File: `docs/img/9-development-environment.png`. 

---
<p align="center"><b>PROJECTION MAPPING</b><br>IPN · ESCOM · Desarrollo de Aplicaciones Móviles Nativas · 2027-1</p>
