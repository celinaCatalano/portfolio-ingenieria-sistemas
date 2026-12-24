# Portfolio — Celina Catalano

Portfolio estático en español para una profesional de sistemas y operaciones. No requiere dependencias ni un servidor de aplicación.

## Publicación

El workflow de GitHub Actions en `.github/workflows/pages.yml` publica el sitio en GitHub Pages cada vez que se actualiza `main`.

1. En GitHub, habilitá **Settings → Pages → Build and deployment → Source: GitHub Actions** si el repositorio todavía no lo seleccionó automáticamente.
2. Esperá a que termine el workflow **Publish portfolio** en la pestaña **Actions**.
3. La URL del sitio será `https://celinacatalano.github.io/portfolio-ingenieria-sistemas/`.

## Desarrollo local

Abrí `index.html` directamente en un navegador o iniciá un servidor estático desde esta carpeta:

```powershell
python -m http.server 8000
```

Después visitá `http://localhost:8000`.

## Privacidad y atribución

El sitio publica únicamente el resumen profesional solicitado. No incluye datos de contacto privados, identificadores de credenciales, fechas personales ni información de pacientes. Los nombres de empresas se presentan como texto para identificar la trayectoria; no se copiaron logotipos oficiales. Los clientes y detalles de entornos no públicos se mantienen anonimizados.

## Personalización

El contenido usa el nombre público de la cuenta de GitHub y resume el CV adjunto. La formación académica se expresa como cursada, sin atribuir títulos no indicados; los cursos se distinguen de certificaciones verificadas. Actualizá el texto de `index.html` y los enlaces de GitHub cuando quieras corregir o ampliar la información.
