# DRIVXIS | Plataforma de Analisis de Futbol

DRIVXIS es una plataforma web para registrar videos de partidos de futbol y generar analitica tactica/fisica a partir del video.

La version actual incluye:

- Autenticacion de usuarios.
- Dashboard protegido.
- Biblioteca de videos.
- Subida local o a storage compatible con S3.
- Cola de analisis con YOLO/ONNX por defecto y NVIDIA LocateAnything-3B opcional para investigacion.
- Persistencia con PostgreSQL y Prisma.

## Demo en video

[![Video de highlights de DRIVXIS](./docs/media/drivxis-highlights.gif)](./docs/media/drivxis-highlights.mp4)

Vista previa sin sonido. El video completo dura 75 segundos y tiene narracion en ingles: landing, subida de un partido, progreso del analisis en vivo, video con seguimiento de jugadores y balon, metricas, reporte PDF y asistente de chat. [Ver el video completo (MP4)](./docs/media/drivxis-highlights.mp4).

> Grabado con la app corriendo en local y datos de demostracion. El clip del partido es un video de muestra procesado con un modelo de deteccion generico (YOLOX), no con el modelo entrenado del proyecto; la capa de seguimiento la dibuja el annotator del proyecto. La conversacion del chat es un ejemplo.

## Stack principal

- Next.js App Router + React + TypeScript
- Tailwind CSS
- Route Handlers en `app/api/**/route.ts`
- PostgreSQL + Prisma
- Zod
- bcryptjs + cookie de sesion firmada
- Storage S3/R2/MinIO o fallback local
- Python + YOLO/ONNX Runtime + ByteTrack + OpenCV
- Vitest

## Ejecutar en local

Guia completa:

- [`docs/RUNNING.md`](./docs/RUNNING.md)

Resumen rapido:

```bash
npm install
copy .env.example .env
npm run prisma:generate
npm run prisma:migrate
npm run dev
```

Abrir:

```txt
http://localhost:3000
```

En desarrollo local, `.env` puede usar `ANALYSIS_AUTO_START=true` para iniciar un worker YOLO por subida. Tambien puede ejecutarse manualmente:

```bash
npm run analysis:worker
```

En produccion, la app web conserva `ANALYSIS_AUTO_START=false` y el consumidor se despliega por separado con `compose.analysis-worker.yml`. LocateAnything permanece disponible con `ANALYSIS_DETECTOR=locateanything` y `compose.analysis-gpu.yml`.

## Documentacion

Indice principal:

- [`docs/INDEX.md`](./docs/INDEX.md)

Documentos clave:

- [`AGENTS.md`](./AGENTS.md) - reglas para Codex dentro del repo.
- [`docs/CODEX.md`](./docs/CODEX.md) - guia para pedir tareas a Codex.
- [`docs/PROJECT_CONTEXT.md`](./docs/PROJECT_CONTEXT.md) - contexto general del proyecto.
- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) - arquitectura.
- [`docs/DATABASE.md`](./docs/DATABASE.md) - base de datos.
- [`docs/API.md`](./docs/API.md) - endpoints y contratos.
- [`docs/ANALYSIS_PIPELINE.md`](./docs/ANALYSIS_PIPELINE.md) - worker y analisis de video.
- [`docs/DEPLOY_VERCEL.md`](./docs/DEPLOY_VERCEL.md) - produccion en Vercel, PostgreSQL, R2 y worker.
- [`docs/UI_GUIDE.md`](./docs/UI_GUIDE.md) - reglas visuales.
- [`docs/ROADMAP.md`](./docs/ROADMAP.md) - mejoras futuras.


## Comandos de verificacion

```bash
npm run typecheck
npm test
npm run build
```
