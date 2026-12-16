# Setup

Este perfil usa elementos dinámicos que se renderizan automáticamente:

- **Typing header**: `readme-typing-svg` (animado, se genera al cargar).
- **Stats + top langs**: `github-readme-stats` (dinámico).
- **Streak**: `streak-stats.demolab.com` (dinámico).
- **Activity graph**: `github-readme-activity-graph` (dinámico).
- **Snake de contribuciones**: generado por GitHub Actions en la rama `output`.

## Cómo publicarlo

1. Crea un repositorio público en GitHub llamado exactamente `Sephir0ath` (mismo nombre que tu usuario).
2. Copia el contenido de esta carpeta al repo:
   - `README.md`
   - `.github/workflows/snake.yml`
3. Haz push a `main`.
4. Ve a **Actions** en el repo y ejecuta manualmente "Generate snake animation" (o espera al cron).
5. Asegúrate de que Actions tenga permisos de escritura:
   - `Settings > Actions > General > Workflow permissions > Read and write permissions`.

## Personalización rápida

- Cambia las líneas del header editando el parámetro `lines=` en la URL de `readme-typing-svg`.
- Cambia el tema de las tarjetas (`theme=github_dark`) por otro soportado por cada servicio.
- Si prefieres ocultar stats privadas, quita `&count_private=true`.

## Nota sobre confiabilidad

Las tarjetas dependen de servicios públicos de terceros. Si alguno cae temporalmente, la imagen puede no cargar; el resto del perfil sigue funcionando.
