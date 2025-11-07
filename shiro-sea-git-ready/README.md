# Shiro Sea - Site (Git-ready)

Este repositorio contiene la versión final del sitio **Shiro Sea** lista para subir a GitHub y desplegar en Netlify.

## Contenido
- `index.html` — página principal (portada con botón integrado).
- `styles.css` — estilos.
- `hero-shiro.jpg` — portada original (no modificar si querés conservar la estética).
- Otros archivos estáticos si están presentes.

## Cómo publicar en Netlify (rápido)
1. Crear un nuevo repositorio en GitHub (por ejemplo `shiro-sea`).
2. Subir todos los archivos de esta carpeta al repo (arrastrar y soltar en GitHub o usar `git` desde tu PC).
3. Ir a Netlify → **Add new site → Import from Git** → conectar a GitHub → seleccionar el repo → Deploy.
   - Build command: (vacío)
   - Publish directory: `/` (raíz)
4. Listo — Netlify desplegará automáticamente cada vez que subas cambios al repo.

## Cómo editar:
- Cambiar el número de WhatsApp:
  - Abrir `index.html` y buscar `PHONE_NUMBER`. Reemplazar por tu número en formato internacional (ej: 5548988299808).
- Cambiar precios:
  - En `index.html`, localizar los `article` con `data-price="1200"` y ajustar (valor en centavos).
- Reemplazar portada:
  - Sustituir `hero-shiro.jpg` por otra imagen con el mismo nombre (o cambiar la referencia en `index.html`).

## Pruebas locales
- Extraer el ZIP y abrir `index.html` en tu navegador para ver en local.

Si querés, yo puedo:  
- Preparar el repo en GitHub (necesitaré acceso), o  
- Subir los archivos a Netlify por vos (necesitaría acceso), o  
- Orientarte paso a paso por WhatsApp/Telegram (vos abrís Netlify y yo te guío).

