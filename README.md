# SimulaBchile

<p align="center">
  <img src="assets/logo.svg" alt="Logo de la aplicación" width="110" />
</p>

[![Versión](https://img.shields.io/badge/Versi%C3%B3n-1.0.0-8b5cf6?style=for-the-badge&logoColor=white&labelColor=4c1d95)](https://github.com/barriagada666-collab) [![Node](https://img.shields.io/badge/Node-339933?style=for-the-badge&labelColor=14532d&logo=node.js&logoColor=white)](https://github.com/barriagada666-collab) [![React](https://img.shields.io/badge/React-0891b2?style=for-the-badge&labelColor=164e63&logo=react&logoColor=white)](https://github.com/barriagada666-collab) [![Vite](https://img.shields.io/badge/Vite-646cff?style=for-the-badge&labelColor=1e1b4b&logo=vite&logoColor=white)](https://github.com/barriagada666-collab)

Simulador interactivo del **examen teórico de conducir Clase B de CONASET Chile**. Según la descripción del proyecto, incluye la base completa de **280 preguntas oficiales con imágenes**, simulacro de **35 preguntas cronometradas**, preguntas críticas de doble puntaje y explorador de estudio.

## Funcionalidades

- Simulacros cronometrados y corrección con explicaciones.
- Explorador del banco de preguntas (`src/data/questions_part1.ts` … `part4.ts`).
- Seguimiento de progreso y gráfico de historial (`ProgressHistoryChart`, `UniqueProgressTracker`).
- Exportación de resultados a PDF con **jsPDF**.
- Modo claro/oscuro y vista de resultados de examen.

## Stack

- **React 19** + **TypeScript** con **Vite 8**.
- **Tailwind CSS 4**, **Lucide React**, **jsPDF**.
- Requiere **Node.js >= 20**.

## Ejecución

```bash
npm install
npm run dev        # Vite en http://localhost:3000
```

Scripts disponibles: `npm run build`, `npm run preview`, `npm run lint`, `npm run type-check`.

## Variables de entorno

`.env.example` declara `GEMINI_API_KEY` y `APP_URL` (esta última para URLs propias y callbacks). En el entorno original AI Studio inyecta estos valores como secretos.

## Estructura

```
src/App.tsx                     Aplicación principal
src/components/                 Preguntas, navegación, resultados, historial, modo oscuro, etc.
src/data/questions*.ts          Banco de preguntas y tipos
src/utils/examHistory.ts        Historial de exámenes
src/utils/pdfExport.ts          Exportación a PDF
src/utils/practiceProgress.ts   Progreso de práctica
build-fix.sh                    Script auxiliar de corrección de build
```
