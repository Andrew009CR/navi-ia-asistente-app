# Navi IA Chat v3

Chat minimal listo para desplegar en **Netlify** con **Funciones** (serverless) que llaman a OpenAI.
Incluye PWA (manifest + service worker) para **instalar en Android** como app.

## 🚀 Despliegue rápido (recomendado vía GitHub)
1) Crea un repositorio en GitHub y **sube todo** el contenido de esta carpeta.
2) Entra a **Netlify → Add new site → Import an existing project** y conecta ese repo.
3) Configuración por defecto:
   - **Build command:** *(vacío)*
   - **Publish directory:** `public`
   - **Functions directory:** `netlify/functions`
4) En Netlify, ve a **Site settings → Environment variables** y agrega:
   - `OPENAI_API_KEY` = *tu clave de OpenAI*
   - *(opcional)* `OPENAI_MODEL` = `gpt-4o-mini` (o el modelo que prefieras)
5) **Deploy**. Abre tu URL pública.

> ⚠️ Opción *Drag & Drop* NO soporta funciones. Usa GitHub/Bitbucket/GitLab o Netlify CLI.

## 🧪 Probar en local (opcional)
- Requiere Node 18+ (mejor 20+).  
- Instala Netlify CLI: `npm i -g netlify-cli`  
- Ejecuta dentro del proyecto:  
  ```bash
  netlify dev
  ```
- Añade tu clave: `netlify env:set OPENAI_API_KEY "sk-..."`  
- Abre `http://localhost:8888`

## 🔑 Variables de entorno
- `OPENAI_API_KEY` (obligatoria)
- `OPENAI_MODEL` (opcional, por defecto `gpt-4o-mini`)
- `OPENAI_BASE_URL` (opcional; por defecto `https://api.openai.com/v1`)

## 📱 Instalar en Android (PWA)
1) Abre tu sitio publicado en **Chrome** (Android).
2) Menú ⋮ → **Agregar a pantalla principal** → **Agregar**.
3) Listo: aparece el ícono **Navi IA** como app. (Se incluyen manifest y SW).

## 🛠️ Personalización
- Cambia el logo en `public/logo.svg` o los íconos en `public/icons/`.
- Ajusta el tono del asistente en `index.html` (`SYSTEM_PROMPT`) o en el frontend.
- Edita estilos directamente en `index.html` (Tailwind-like minimal CSS nativo).

## ❓Problemas comunes
- **CORS**: La función ya devuelve los headers `Access-Control-Allow-*`.
- **401/429 de OpenAI**: Revisa `OPENAI_API_KEY` y el uso/plan del modelo.
- **Drag & Drop no funciona**: Debes usar **repo + funciones** (o Netlify CLI).

---
Hecho para ti con 💙. Disfruta **Navi IA Chat v3**.
