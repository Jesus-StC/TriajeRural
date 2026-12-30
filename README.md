# TriageVoz Rural

> **Prototipo académico PWA multimodal de pre-triaje rural** con soporte de voz y texto en español y quechua (experimental).  
> Presentado en la **Feria de Experimentos y Proyectos ABET 2026-II** — Curso Interacción Humano-Computadora (`CC451`, Grupo 10), **Universidad Nacional de Ingeniería (UNI)**.

![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=node.js&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Persistencia-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=github-actions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## Descripción

**TriageVoz Rural** busca reducir barreras de accesibilidad e idioma en procesos de **pre-triaje** en contextos rurales. Permite que el paciente registre síntomas mediante una interfaz táctil guiada, voz o texto, y ofrece al personal de salud una bandeja organizada para revisar cada caso con apoyo descriptivo opcional de IA.

> **Aviso:** Prototipo estrictamente académico. Utiliza únicamente datos ficticios. Las salidas generadas por IA son descriptivas, requieren revisión humana y **no constituyen diagnóstico ni tratamiento médico**.

---

## Funcionalidades principales

- **Identificación del paciente:** búsqueda por DNI y nombre, autocompletado y consulta de triajes previos.
- **Flujo multimodal accesible:** formulario táctil de cuatro pasos, entrevista por voz y texto, silueta corporal interactiva y diseño tipo **PWA** (Progressive Web App).
- **Soporte bilingüe:** interfaz y experiencia de voz en **español** y **quechua** *(experimental)*.
- **Revisión asistida por IA (opcional):** normalización y revisión clínica descriptiva mediante APIs de **Gemini** y **Groq**, sujeta a validación humana.
- **Vista del personal de salud:** bandeja de casos pendientes y atendidos con respuesta profesional revisada.
- **Persistencia local compartida:** base de datos **SQLite** con plantilla inicial versionada para facilitar nuevas instalaciones.

---

## Arquitectura

```mermaid
flowchart LR
    U["Paciente / Personal de salud"] --> PWA["Frontend PWA (public/)"]
    PWA --> SRV["Backend Node.js (server.mjs)"]
    SRV --> DB[("SQLite (db/sqlite-store.mjs)")]
    SRV --> AI["APIs de IA (Gemini / Groq)"]
    SRV --> VOZ["Servicios de Voz (STT / TTS Python)"]
```

### Estructura del proyecto

```text
├── public/                  # Interfaz PWA, accesibilidad, i18n (es/qu) y controles de voz
├── db/                      # Capa de persistencia SQLite
├── data/                    # Plantilla inicial versionada (triagevoz.inicial.db) y datos ficticios
├── voice-engine/            # Motores TTS en Python (Kokoro y Quechua)
├── voice-assets/            # Caché y recursos de voz
├── tests/                   # Pruebas automatizadas con node --test
├── scripts/                 # Utilidades de inspección y smoke test
├── docs/                    # Guías de base compartida, voz local y despliegue
├── .github/workflows/       # Pipeline de CI en GitHub Actions
├── server.mjs               # Servidor principal Node.js
├── assistant.mjs            # Lógica conversacional
├── gemini-api.mjs           # Integración con API de Gemini
├── voice-service.mjs        # Orquestación de síntesis de voz (TTS)
├── live-stt.mjs             # Procesamiento de voz a texto (STT)
└── Dockerfile               # Imagen de producción (Railway)
```

---

## Stack tecnológico

- **Frontend:** JavaScript (ES Modules), HTML5, CSS3, PWA, internacionalización (`es` / `qu`).
- **Backend:** Node.js 24 (`server.mjs`, `assistant.mjs`, `voice-service.mjs`, `live-stt.mjs`).
- **Base de datos:** SQLite (`db/sqlite-store.mjs`).
- **IA y Voz:** Gemini API, Groq API, Python (`kokoro_tts.py`, `quechua_tts.py`), `ffmpeg`, `espeak-ng`.
- **Infraestructura y calidad:** Docker (`Dockerfile`, `Dockerfile.kokoro`, `Dockerfile.quechua`), GitHub Actions CI, `node --test`, configuración documentada para Railway.

---

## Instalación y ejecución local

### Requisitos
- **Node.js 24** (recomendado; mínimo `>=22.13.0`)
- **Git**
- Navegador moderno (el micrófono requiere permisos del navegador)

### Pasos

```bash
git clone https://github.com/Jesus-StC/<nombre-del-repo>.git
cd <nombre-del-repo>
npm ci
npm start
```

Luego abre **`http://localhost:4173`** en tu navegador.

### Variables de entorno (opcional, para servicios de IA)

Copia `.env.example` a `.env` y configura tus propias claves privadas de **Groq** y **Gemini**.  
No subas nunca el archivo `.env` al repositorio.

---

## Pruebas e integración continua

Ejecutar la suite de pruebas local:

```bash
npm test
```

Smoke test de despliegue:

```bash
node scripts/pc4-smoke-railway.mjs
```

El repositorio incluye el workflow [`.github/workflows/validar-integracion.yml`](.github/workflows/validar-integracion.yml), que en cada `push` o `pull_request` a `main`:
1. Verifica la sintaxis de los módulos principales (`node --check`).
2. Instala `ffmpeg`.
3. Ejecuta las pruebas automatizadas (`npm test`).

---

## Despliegue y documentación adicional

- [Despliegue local y Railway](docs/DESPLIEGUE_PC4_LOCAL_Y_RAILWAY.md)
- [Configuración de base compartida](docs/BASE_COMPARTIDA.md)
- [Variables de entorno de ejemplo para Railway](docs/VARIABLES_RAILWAY_EJEMPLO.txt)
- [Voz local](docs/VOZ_LOCAL.md)

---

## Licencia y seguridad

- Uso exclusivo de **datos ficticios** (no ingresar datos clínicos reales ni publicar claves API).
- El soporte en **quechua** es experimental.
- Distribuido bajo licencia **MIT** (ver [`LICENSE`](LICENSE)).
