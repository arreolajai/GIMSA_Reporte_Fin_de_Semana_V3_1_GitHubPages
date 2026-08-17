# GIMSA Reporte de Fin de Semana V3

PWA offline-first optimizada para GitHub Pages.

## Publicación
1. Crea un repositorio, por ejemplo `GIMSA-Reporte-Fin-de-Semana`.
2. Sube todo el contenido de esta carpeta, incluido `.nojekyll`.
3. GitHub → Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
4. Abre la URL que GitHub genere.

## Funciones
Crear, editar sobre el mismo ID/folio, autosave, actividades, fotografías, personal sábado/domingo, historial, duplicar, eliminar, PDF local, compartir PDF/WhatsApp, respaldo/restauración y PWA.

## WhatsApp
La app intenta compartir el PDF real mediante Web Share API. Si el navegador no permite compartir archivos, descarga el PDF y ofrece WhatsApp Web como alternativa.

## Datos
Los reportes se almacenan localmente en IndexedDB. GitHub Pages solo sirve los archivos de la aplicación. Haz respaldos periódicos.
\n\n## Corrección V3.1\nSe corrigió la inicialización del editor: al entrar directamente a “Nuevo reporte” se crea y carga un reporte editable. Los botones “+ Actividad”, “+ Persona” y “Guardar cambios” funcionan también al abrir la URL directamente. Los campos de actividades y nombres de guardia son editables y se guardan automáticamente en IndexedDB.\n
## creado pro jaime arreola
