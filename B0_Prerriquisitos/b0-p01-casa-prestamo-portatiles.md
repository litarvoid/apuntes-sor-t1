- Alumno: Youcef Kaid
    
- Bloque: B0 — Prerrequisitos
    
- Fase / ejercicio: Fase 0.8 — Práctica 01 Casa: Préstamo de portátiles
    
- Fecha de inicio: 30/11/2026
    
- Fecha de entrega: 30/11/2026
    

🎯 **Qué se pedía** Crear desde cero una bóveda local independiente (`Boveda_HTML_Casa`) con un proyecto web de préstamo de portátiles y un repositorio Git propio conectado por SSH a un nuevo repositorio remoto en GitHub (`sor-web-prestamo-portatiles-casa`). El objetivo era registrar tres versiones evolutivas de la web (ignorando vídeos locales mediante `.gitignore`), viajar al primer _commit_ para inspeccionarlo y regresar a la versión actual.

⌨️ **Comandos y pasos importantes**

- `git --version` / `git config --global user.name` / `ssh -T git@github.com` — Comprueban la instalación de Git, la identidad global del autor y la conexión SSH activa con GitHub antes de iniciar el proyecto.
    
- `git init` / `git branch -M main` — Inicializa un repositorio local vacío dentro de `01_Proyecto` y renombra la rama principal a `main`.
    
- `git remote add origin <SSH>` / `git remote -v` — Vincula el repositorio local con el nuevo repositorio remoto en GitHub y verifica las URLs configuradas.
    
- `git status --short --untracked-files=all` — Muestra el estado abreviado de los archivos preparados, modificados y sin seguimiento desplegando cada ruta completa.
    
- `git diff <archivo>` / `git diff --cached --stat` — Compara los cambios sin preparar frente al índice, o bien ofrece un resumen estadístico de lo ya preparado para el _commit_.
    
- `git check-ignore -v <ruta>` — Verifica qué regla exacta de `.gitignore` está excluyendo un archivo (como los clips `.mp4`).
    
- `git add <ruta>` / `git commit -m "mensaje"` / `git push -u origin main` — Prepara archivos de forma selectiva o global, crea una instantánea en el historial y la publica en GitHub.
    
- `git switch --detach <hash>` / `git switch main` — Permite inspeccionar temporalmente un _commit_ antiguo en modo _HEAD detached_ y volver después al estado actual de la rama `main`.
    
- `git log --oneline` — Muestra el historial resumido con los códigos abreviados y mensajes de cada entrega.
    

🛠️ **Qué he hecho**

1. Con OBS grabando desde el principio, verifiqué en Git Bash mi versión de Git, mi nombre/correo globales y mi clave SSH contra GitHub (`H0`).
    
2. Creé la bóveda local `Boveda_HTML_Casa` fuera de OneDrive con las carpetas `00_Grabaciones` y `01_Proyecto` (`00_Bitacora` y `web`), dejé preparada esta bitácora y creé `.gitignore` para excluir archivos de vídeo (`*.mp4`, `*.mkv`, `*.mov`) y metadatos del sistema (`H1`–`H2`).
    
3. Desarrollé la primera portada `web/index.html` mostrando el equipo 01 como disponible, la comprobé en el navegador, inicialicé Git dentro de `01_Proyecto`, conecté el remoto `sor-web-prestamo-portatiles-casa` por SSH y subí la **Versión 1** (`H2b`–`H5`).
    
4. Modifiqué `web/index.html` cambiando el estado del portátil a _reservado para mantenimiento_, revisé los cambios con `git diff` y subí la **Versión 2** (`H6`).
    
5. Añadí `web/normas.html`, `web/contacto.html`, la imagen `web/imagenes/portatil.png` y los enlaces en la portada, además de guardar dos clips reales (`revision-01.mp4` y `revision-02.mp4`) en `web/videos/`. Comprobé con `git check-ignore` que los vídeos quedaban ignorados, preparé uno a uno los cuatro archivos válidos y subí la **Versión 3** (`H7`).
    
6. Consulté el código del primer _commit_ con `git log --oneline`, viajé a él mediante `git switch --detach` para comprobar en el navegador la web inicial, y regresé a la entrega actual con `git switch main` (`H7b`).
    
7. Mostré el historial, el remoto y el estado final limpio antes de detener OBS, subí el vídeo `B0. P01 Casa Préstamo de portátiles` en _No listado_ a su playlist con las marcas de tiempo reales, y completé y subí esta bitácora como cuarto _commit_ documental (`H8`).
    

🚩 **Qué me ha fallado y cómo lo he resuelto**

- _(Si te fue todo bien a la primera, deja simplemente "Nada"; si te ocurrió alguno de los fallos habituales de la práctica, deja este ejemplo):_
    
- **Mensaje:** `HEAD detached at <hash>` tras ejecutar `git switch --detach`.
    
    - **Solución:** No era un error, sino el comportamiento normal al inspeccionar un _commit_ antiguo directamente; tras comprobar la web en el navegador regresé a la rama principal ejecutando `git switch main` sin modificar ni guardar cambios allí.
        

🤔 **Respuestas a las preguntas**

1. **¿Por qué `git init` se hizo en `01_Proyecto` y no en la raíz de la bóveda?** Porque así el repositorio controla únicamente los archivos del proyecto y su bitácora, dejando fuera la carpeta `00_Grabaciones` (donde se guarda el vídeo pesado de la entrega) y la configuración interna `.obsidian/`, evitando subir archivos innecesarios a GitHub.
    
2. **¿Qué mostró `git status` antes de `add`, después de `add` y después de `commit`?** Antes de `add` mostró los archivos nuevos como sin seguimiento (_untracked_) o modificados en rojo; después de `add` los mostró preparados en verde para el siguiente _commit_ (_Changes to be committed_); y después de `commit` mostró el árbol de trabajo limpio (_working tree clean_) sin cambios pendientes.
    
3. **¿Por qué creaste un repositorio de GitHub propio y lo conectaste con `git remote add origin`?** Porque este proyecto de casa es completamente independiente del repositorio del centro (`sor-web-prestamo-portatiles-casa`) y necesitaba su propio alojamiento remoto vacío en GitHub para publicar sus _commits_ y respaldar su historial.
    
4. **¿Por qué las páginas nuevas aparecen en `git status` pero no en `git diff web/index.html`?** Porque `git status` inspecciona todo el directorio del proyecto e informa de archivos nuevos sin seguimiento (_untracked_), mientras que `git diff web/index.html` compara exclusivamente el contenido de un archivo concreto ya seguido en disco frente a su versión en el índice.
    
5. **¿Cómo has comprobado que los vídeos existen pero no se van a subir?** Comprobé en el explorador de archivos que ambos clips `.mp4` siguen en `web/videos/` y ejecuté `git check-ignore -v web/videos/revision-01.mp4 web/videos/revision-02.mp4`, confirmando que la regla `*.mp4` del archivo `.gitignore` los excluye y no aparecen en `git status`.
    
6. **¿Qué muestra `git diff --cached --stat` después de preparar los cuatro archivos?** Muestra un resumen estadístico con los nombres de los cuatro archivos preparados en el índice (`web/index.html`, `web/normas.html`, `web/contacto.html` y `web/imagenes/portatil.png`) junto con el número de líneas añadidas o modificadas antes de confirmar el _commit_.
    
7. **¿Qué cambia al visitar el primer _commit_ y qué recuperas al volver a `main`?** Al viajar al primer _commit_ (`--detach`), el directorio de trabajo retrocede al estado inicial: `index.html` vuelve a mostrar _«Equipo 01: disponible.»_ y desaparecen `normas.html`, `contacto.html` y la imagen. Al volver a `main`, se recuperan la portada actualizada con el estado de mantenimiento, los enlaces, las páginas adicionales, la imagen y todo el historial de _commits_.
    
8. **¿Por qué esta web necesita historial? ¿Qué aportaría GitHub si otro técnico trabajase contigo?** El historial permite auditar qué cambios se entregaron en cada momento, saber quién los hizo y recuperar una versión funcional anterior si una modificación rompe la página. Si otro técnico trabajase conmigo, GitHub serviría como repositorio remoto centralizado para compartir el código, sincronizar cambios mediante `pull` y `push` y coordinar el desarrollo sin pisarnos el trabajo.
    
9. **Si mañana corriges una errata en `normas.html`, ¿qué pasos repites y cuáles no?** **No repito** la creación de la bóveda, `git init`, la creación del repositorio en GitHub ni `git remote add origin` (porque ya están configurados). **Sí repito** el ciclo diario: `git pull` al empezar, editar y guardar `web/normas.html`, revisar con `git status` y `git diff`, y subir el cambio con `git add web/normas.html`, `git commit -m "..."` y `git push`.
    

🔗 **Enlaces**

- Vídeo de esta fase: [https://youtu.be/XXXXXXXXXXX](https://youtu.be/XXXXXXXXXXX) _(recuerda sustituir por el enlace real con sus capítulos)_
    
- Playlist: B0.P01 Casa Préstamo de portátiles con Git y GitHub _(recuerda pegar aquí también la URL de la playlist)_
    

💭 **Dudas / a repasar**

- Repasar cómo trabajar con ramas paralelas y resolver posibles conflictos cuando dos técnicos editan el mismo archivo simultáneamente (que se verá en fases posteriores)