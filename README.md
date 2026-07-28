# Imprime con Mary — sitio web

Sitio estático de una sola página (`index.html`). No necesita build ni dependencias.

## Cómo subirlo a GitHub

1. Crea un repositorio nuevo en GitHub (por ejemplo `imprime-con-mary`).
2. En tu computadora, dentro de esta carpeta, corre:
   ```
   git init
   git add .
   git commit -m "Primera version del sitio"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/imprime-con-mary.git
   git push -u origin main
   ```

## Cómo publicarlo en Vercel

1. Entra a https://vercel.com y da clic en "Add New… > Project".
2. Elige el repositorio `imprime-con-mary` que acabas de subir a GitHub.
3. Vercel detecta que es un sitio estático (no pide "Framework Preset", déjalo en "Other").
4. No necesitas configurar "Build Command" ni "Output Directory" — déjalos vacíos.
5. Da clic en "Deploy" y en un par de minutos te da la URL pública.

Cada vez que subas cambios nuevos a la rama `main` en GitHub, Vercel vuelve a publicar el sitio automáticamente.
