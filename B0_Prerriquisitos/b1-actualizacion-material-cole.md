- Alumno: Youcef Kaid
    
- Bloque: B1 — Entorno
    
- Fase / ejercicio: 0120.1_1 — Actualización de Material (Cole)
    
- Fecha de inicio: 27/11/2026
    
- Fecha de entrega: 27/11/2026
    

🎯 **Qué se pedía** Sustituir por completo mi copia antigua del repositorio `bloque-1-entorno` por la nueva versión reorganizada del profesor, eliminando tanto el repositorio remoto en GitHub como la carpeta local `B1_Entorno`, creando un repositorio limpio desde la plantilla actualizada y verificando que estuviera al día mediante terminal.

⌨️ **Comandos y pasos importantes**

- `cd ~` — Sitúa la terminal en el directorio personal del usuario antes de clonar (o en la ruta donde corresponda ubicar `B1_Entorno` dentro de la estructura local).
    
- `git clone git@github.com:TU-USUARIO/bloque-1-entorno.git B1_Entorno` — Descarga el nuevo repositorio desde GitHub y fuerza a que la carpeta local se llame exactamente `B1_Entorno` en lugar de `bloque-1-entorno`.
    
- `ls` — Lista el contenido de la carpeta descargada para comprobar que aparecen las tres nuevas carpetas de laboratorio (`B1_Lab_VirtualBox`, `B1_Lab_HyperV` y `B1_Lab_Comun`).
    
- `git log --oneline -1` — Muestra únicamente el último _commit_ del historial en una sola línea para confirmar que la fecha corresponde a la actualización (`2026-11-26`).
    
- `git add .` / `git commit -m "..."` / `git push` — Sube esta entrada de bitácora al repositorio de apuntes en GitHub para que quede registrada en la entrega.
    

🛠️ **Qué he hecho**

1. Revisé la carpeta local `B1_Entorno` para confirmar que no quedaba ningún archivo o apunte personal mío dentro antes de borrarla.
    
2. Entré en GitHub a mi repositorio antiguo `bloque-1-entorno`, fui a _Settings → Danger Zone → Delete this repository_ y lo eliminé definitivamente.
    
3. Cerré VS Code y cualquier terminal abierta en esa ruta y borré por completo la carpeta local `B1_Entorno`.
    
4. Abrí el repositorio actualizado del profesor (`sor-iesjj/bloque-1-entorno`), pulsé en _Use this template → Create a new repository_ y creé mi nuevo repositorio público llamado `bloque-1-entorno`.
    
5. Abrí Git Bash, cloné mi nuevo repositorio pasando `B1_Entorno` como segundo argumento y verifiqué con `ls` y `git log --oneline -1` que estaban las tres carpetas nuevas y el _commit_ del `2026-11-26`.
    
6. Creé este archivo de bitácora `b1-actualizacion-material-cole.md` en mi carpeta de apuntes, lo subí a GitHub con `commit` y `push`, y subí la grabación completa a YouTube (_No listado_) con sus marcas de tiempo.
    

🚩 **Qué me ha fallado y cómo lo he resuelto**

- _(Si te fue todo bien a la primera, deja simplemente "Nada"; si te pasó algo al borrar o clonar, aquí tienes el fallo más habitual en este paso):_
    
- **Error:** Windows no me dejaba borrar la carpeta `B1_Entorno` porque indicaba que estaba en uso por otro programa.
    
    - **Solución:** Tenía una ventana de terminal abierta dentro de esa ruta; la cerré por completo y volví a eliminar la carpeta sin problemas.
        

🤔 **Respuestas a las preguntas**

1. **¿Qué tres carpetas tiene el repositorio nuevo y qué guarda cada una?** Tiene `B1_Lab_VirtualBox` (con las fichas y prácticas específicas para virtualizar con VirtualBox), `B1_Lab_HyperV` (con las prácticas adaptadas al hipervisor Hyper-V) y `B1_Lab_Comun` (con el material y las fichas comunes independientes de la herramienta de virtualización).
    
2. **¿Por qué el segundo argumento de `git clone` es obligatorio? ¿Qué habría pasado sin él?** Porque indica el nombre exacto que debe tener la carpeta en nuestro ordenador al descargarse (`B1_Entorno`). Sin ese segundo argumento, Git habría creado una carpeta llamada `bloque-1-entorno` (el nombre del repositorio en GitHub), rompiendo la estructura estándar de carpetas de la bóveda del curso.
    
3. **¿Qué se puede deshacer: borrar la carpeta local o borrar el repositorio de GitHub?** Borrar la carpeta local sí se puede deshacer, porque mientras el repositorio siga existiendo en GitHub basta con volver a hacer `git clone` para recuperarla. En cambio, eliminar el repositorio en GitHub (_Delete this repository_) es permanente y no se puede deshacer.
    
4. **¿Con qué comando compruebas que estás en la versión nueva? ¿Qué tiene que decir la respuesta?** Se comprueba ejecutando `git log --oneline -1` dentro de la carpeta del repositorio. En la respuesta tiene que aparecer el último _commit_ con la fecha `2026-11-26`.
    
5. **¿Qué es _Use this template_ y en qué se diferencia de un _fork_?**_Use this template_ crea un repositorio nuevo e independiente en nuestra cuenta copiando únicamente los archivos actuales de la plantilla, con un historial limpio y sin vinculación con el repositorio original. Un _fork_, en cambio, crea una copia vinculada al repositorio del autor original que arrastra todo su historial de _commits_ previo y está pensada para colaborar o enviar cambios de vuelta (_pull requests_).
    
6. **¿Había algo tuyo en el repositorio viejo? Si lo había, ¿dónde lo guardaste?** No había nada mío dentro porque mis apuntes y bitácoras los guardo siempre en su propio repositorio (`apuntes-sor-t1` / `Trimestre_1`), tal como marcan las normas del curso. _(Si tenías algún archivo personal dentro, cambia esta frase indicando qué archivo era y que lo moviste a tu carpeta de apuntes antes de borrar)._
    

🔗 **Enlaces**

- Vídeo de esta fase: https://youtu.be/JpKrCyFcFW4?si=SilqLdHQfwHWeQTF
- Playlist: B1_Entorno https://www.youtube.com/playlist?list=PLYcyy4R1y02A
    

💭 **Dudas / a repasar**

- Revisar en qué consiste cada una de las cuatro variantes (Opciones A a D) de la práctica `B1.16a` dentro del nuevo material.