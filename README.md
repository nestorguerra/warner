# Plan Parque Warner

Web app estática de una sola página (SPA sin rutas) para consultar una agenda sugerida del Parque Warner.

## Estructura
- `index.html`: toda la app aquí, con Tailwind via CDN.  
- `.gitignore`: por higiene.  
- `LICENSE`: MIT.

## Cómo probar en local
Abre `index.html` directamente en tu navegador.
Si prefieres un servidor local:
```bash
python3 -m http.server 8000
# luego ve a http://localhost:8000
```

## Publicar en GitHub Pages
Opción simple sin builds:
1. Crea un repo nuevo y sube estos archivos.
2. En **Settings › Pages**, en **Source** elige **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/root` (o `/`).
4. Guarda. La URL aparecerá en ese panel en unos segundos.

> Si usas una rama distinta, ajústalo en Pages. No hace falta workflow.

## Créditos
© 2025 Néstor Guerra. MIT License.
