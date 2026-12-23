[readme_qa_prep_studio_ia.md](https://github.com/user-attachments/files/36769414/readme_qa_prep_studio_ia.md)
# 🐛 QA Prep Studio

**QA Prep Studio** es una aplicación web interactiva y gamificada en un solo archivo (`index.html`) diseñada para estudiar y practicar para entrevistas técnicas de **QA Engineer (Junior / Intermedio)**.

Combina una **guía de estudio completa**, **flashcards dinámicas**, un **quiz gamificado**, un **constructor de bugs en Jira** y un **roleplay en vivo con IA (Camila, QA Lead)** usando la API de Gemini.

## ✨ Características principales

* **📚 Guía de Estudio Interactiva (9 módulos con definiciones "Qué es y para qué se usa"):**
  1. **Flujo Ágil, DoR, DoD y Pesaje de HDU** (Scrum, Shift-Left, escala Fibonacci).
  2. **Gestión de Pruebas en Jira + Xray** (Trazabilidad, estados `PASSED` / `FAILED` / `BLOCKED` y estructura de un Bug).
  3. **Pruebas de API REST / JSON y Newman** (Métodos HTTP, códigos de estado, aserciones en Postman y CLI para CI/CD).
  4. **SQL para QA** (`INNER JOIN`, `LEFT JOIN` para huérfanos y `GROUP BY` + `HAVING` para duplicados).
  5. **SAP FI** (Partidas abiertas vs. compensadas, conciliación bancaria, abonos, `FB08` vs. `FBRA`, T-Codes y *edge cases*).
  6. **TypeScript para QA** (`interface`, *Union Types*, `any` vs. `unknown` vs. `void`, `async/await` y Playwright).
  7. **Playwright** (*Locators* resilientes como `getByRole`/`getByLabel`, *auto-waiting*, *web-first assertions*, *Page Object Model* y pruebas de API con `request`).
  8. **Git & CI/CD básico para QA** (Ramas, *Pull Requests*, conflictos y flujos en GitHub Actions).
  9. **Tácticas y Técnicas de Prueba QA** (Partición de Equivalencia, Valores Límite, *Smoke* / *Sanity* / Regresión y Severidad vs. Prioridad).

* **🃏 Flashcards (36 tarjetas + IA):** Modo 3D giratorio, filtro por categoría, opción de **Barajar** y generación automática de nuevas tarjetas con IA al marcar *"La domino"*.
* **🏆 Quiz Interactivo (36 preguntas + IA):** Retroalimentación inmediata, **Ronda rápida (8)**, **Quiz completo (36)** y botón **Nuevo Quiz IA** (9 preguntas sin repetir anteriores).
* **💻 Simulador Práctico:**
  * **Constructor de Bug en Jira:** Evalúa tu redacción (título objetivo, resultado esperado y resultado obtenido).
  * **Roleplay IA en Vivo con Camila (QA Lead):** Conversación dinámica con retroalimentación tipo `[Profesor]`, pistas bajo demanda y repreguntas adaptadas al tema que elijas.
* **🎮 Gamificación y UX:** Sistema de **XP**, **racha**, barra de **progreso** guardada en `localStorage` y selector de **modo claro / oscuro**.

## 🚀 Cómo usar la app

### Opción 1: GitHub Pages (Recomendado)
1. Sube `index.html` y este `README.md` a tu repositorio público en GitHub.
2. Ve a **Settings** → **Pages**.
3. En **Branch**, selecciona `main` y la carpeta `/ (root)`, luego haz clic en **Save**.
4. Abre tu enlace público (`https://TU-USUARIO.github.io/qa-prep-studio/`).

### Opción 2: En local (VS Code)
1. Clona o descarga el repositorio.
2. Abre la carpeta en **Visual Studio Code**.
3. Ejecuta `index.html` con la extensión **Live Server** (clic derecho → *Open with Live Server*).

## 🔐 Configuración segura de la API Key de Gemini

La app funciona **sin API Key** para la Guía, las 36 Flashcards, las 36 preguntas del Quiz y el Constructor de Bugs.

Si deseas activar las funciones de IA (**Camila en vivo**, **Flashcards dinámicas** y **Quiz IA**):
1. Obtén tu clave gratuita en [Google AI Studio](https://aistudio.google.com/apikey).
2. Dentro de la app, haz clic en el ícono de **llave** (arriba a la derecha).
3. Pega tu API Key y presiona **Guardar**.

> **⚠️ Importante de seguridad:** La clave se guarda **únicamente en tu navegador (`localStorage`)**. **Nunca** escribas ni subas tu API Key directamente dentro del código en un repositorio público de GitHub.

## 🛠️ Tecnologías utilizadas

* **HTML5** y **JavaScript (Vanilla)**
* **Tailwind CSS** (CDN)
* **Font Awesome** & **Google Fonts** (`Inter` y `JetBrains Mono`)
* **Google Gemini API** (`gemini-3-flash-preview`)
* **LocalStorage** para persistencia de progreso y configuración

## 📱 Tip: Úsala como app en tu celular

* **iPhone (Safari):** Abre el enlace → **Compartir** → **Agregar a inicio**.
* **Android (Chrome):** Abre el enlace → menú de **3 puntos** → **Agregar a la pantalla principal**.

*Hecho para practicar a diario y llegar con seguridad a tu próxima entrevista técnica de QA.*
