# Control de Finca — convertir a APK con GitHub

## Pasos
1. Crea una cuenta en https://github.com y un repositorio nuevo.
2. Sube **todo el contenido de esta carpeta** (con "Add file → Upload files", arrastrando los archivos, NO copiando y pegando el código). Debe quedar así:
   - `.github/workflows/build-apk.yml`
   - `assets/` con 3 imágenes (icon-only, icon-foreground, icon-background)
   - `www/index.html` (unos 32 KB)
   - `capacitor.config.json`, `package.json`, `.gitignore`
3. Pestaña **Actions**: la compilación arranca sola (5 a 10 min). Si falta un archivo, te dice cuál.
4. Al terminar, en **Artifacts** descarga `control-finca-apk` y dentro está `app-debug.apk`.
5. Desinstala la versión anterior e instala la nueva. En la pantalla de ingreso debe verse abajo "Versión v3".

Los datos viven dentro de la app: guarda copias de seguridad de cada finca desde Ajustes.
