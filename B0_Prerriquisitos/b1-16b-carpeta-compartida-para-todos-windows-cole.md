- Alumno: Youcef Kaid
- Bloque: B1 — Entorno
- Fase / ejercicio: B1.16b — Carpeta compartida para todos (Windows y Windows) (Cole / Casa)
- Fecha de inicio: 04/12/2026
- Fecha de entrega: 04/12/2026

🎯 **Qué se pedía**
Activar la detección de redes y el uso compartido de archivos en perfil privado en ambas máquinas virtuales (`b1-w11-srv` y `b1-w11-cli`), crear cuatro usuarios locales (`juan`, `pedro`, `maria` y `ana`) con idéntica contraseña en los dos equipos, compartir la carpeta `C:\Compartida` abriendo tanto los permisos del recurso compartido como los permisos NTFS, y comprobar que cada usuario puede conectar la unidad de red `S:` desde el cliente para crear y eliminar archivos.

### Tabla de actividad de usuarios en la unidad `S:` (Paso 6)

| Usuario | Qué hace | ¿Le ha dejado? |
| :--- | :--- | :--- |
| **juan** | Crea `juan_1.txt` y borra `servidor_1.txt` | Sí |
| **pedro** | Crea `pedro_1.txt` y `pedro_2.txt`; borra `servidor_2.txt`, `servidor_3.txt` y `servidor_4.txt` | Sí |
| **maria** | Crea `maria_1.txt` y borra `juan_1.txt` | Sí |
| **ana** | Crea `ana_1.txt` y borra `pedro_1.txt` | Sí |

*(Contraseña de laboratorio utilizada para los 4 usuarios: `...` — anotar aquí la clave temporal usada).*

⌨️ **Comandos y pasos importantes**
- `ping -4 W11-SRV` *(o `ping -4 b1-w11-srv`)* — Comprueba desde el cliente que encuentra al servidor por su nombre de equipo en la red local sin servidor DNS intermedio.
- `lusrmgr.msc` / `New-LocalUser` — Abre la consola de *Usuarios y grupos locales* para dar de alta a `juan`, `pedro`, `maria` y `ana` dentro del grupo `Usuarios` con contraseña que nunca expira.
- `Propiedades → Compartir → Uso compartido avanzado` / `New-SmbShare` — Configura la **primera cerradura** (recurso compartido `Compartida` con `Control total` para `Todos`).
- `Propiedades → Seguridad` / `icacls` — Configura la **segunda cerradura** (permisos NTFS otorgando `Modificar` a `Usuarios autentificados`).
- `\\W11-SRV` *(o `\\192.168.100.10`)* / `net view` — Accede por ruta UNC a los recursos compartidos del servidor desde el Explorador de archivos.
- `compmgmt.msc` (`Carpetas compartidas → Sesiones`) / `Get-SmbSession` — Muestra en tiempo real en el servidor qué usuario y desde qué equipo está conectado por SMB.
- `Conectar a unidad de red` / `net use S: \\W11-SRV\Compartida /persistent:yes` — Asigna la letra `S:` en el cliente a la carpeta compartida del servidor de forma persistente.
- `Explorador → Ver → Detalles → Columna Propietario` / `Get-Acl` — Verifica en `C:\Compartida` qué usuario del servidor figura como propietario de cada archivo restante (`servidor_5.txt`, `pedro_2.txt`, `maria_1.txt` y `ana_1.txt`).

🛠️ **Qué he hecho**
1. Arranqué ambas máquinas virtuales desde el estado `Red OK` de la `B1.16a`, inicié OBS y me presenté mostrando mi identidad.
2. En **Configuración de uso compartido avanzado**, activé *Detección de redes* y *Uso compartido de archivos e impresoras* exclusivamente en **Redes privadas** y mantuve activado el *Uso compartido con protección por contraseña* en ambas VM, verificando después el alcance por nombre con `ping -4`.
3. Abrí `lusrmgr.msc` en los dos equipos y creé los cuatro usuarios (`juan`, `pedro`, `maria` y `ana`) con la misma contraseña de laboratorio, desmarcando el cambio obligatorio de contraseña y marcando que nunca expira.
4. Activé la visualización de extensiones de archivo en el servidor, creé `C:\Compartida` y generé dentro los cinco ficheros de texto (`servidor_1.txt` hasta `servidor_5.txt`).
5. Compartí `C:\Compartida` configurando sus dos cerraduras: permiso de recurso compartido en `Control total` para `Todos`, y permiso NTFS `Modificar` para `Usuarios autentificados`.
6. Desde el cliente con mi usuario inicial (`b1w11cli` / `b1-w11-srv`), accedí a `\\W11-SRV` autenticándome manualmente con credenciales del servidor sin guardarlas, comprobando la sesión abierta en `compmgmt.msc`.
7. Fui iniciando sesión en el cliente uno por uno con `juan`, `pedro`, `maria` y `ana`, conectando la unidad `S:` sin que pidiera contraseña, verificando su sesión activa en el servidor y realizando las creaciones y borrados indicados en la tabla (cerrando sesión entre cada usuario).
8. Comprobé en el servidor que quedaban exactamente los 4 archivos previstos (`servidor_5.txt`, `pedro_2.txt`, `maria_1.txt` y `ana_1.txt`) junto a su columna *Propietario*, apagué las máquinas y tomé las instantáneas finales `B1.16b Cole Compartida OK` *(o `Casa`)*.

🚩 **Qué me ha fallado y cómo lo he resuelto**
- Nada. *(Si tuviste algún error real como `0x80070035` o error `1219` por no cerrar sesión, bórralo y escribe aquí qué te pasó y cómo lo solucionaste).*

🤔 **Respuestas a las preguntas**
1. **En el Paso 5 el servidor te pidió contraseña y en el Paso 6, con `juan`, no. Explica con tus palabras por qué. ¿Qué tendrías que hacer para que `b1w11cli` entrara en `W11-SRV` sin que se la pidiera?**
   En un grupo de trabajo cada ordenador gestiona su propia lista local de cuentas. En el Paso 5, `W11-SRV` no conocía al usuario del cliente y pidió credenciales; en cambio, en el Paso 6 existía un usuario llamado exactamente `juan` con la misma contraseña en ambos equipos, por lo que Windows envió automáticamente esas credenciales por detrás sin preguntar. Para que `b1w11cli` entrara sin pedir clave habría que crear también en `W11-SRV` una cuenta llamada `b1w11cli` con exactamente la misma contraseña.
2. **Explica para qué sirve el `juan` del cliente y para qué sirve el `juan` del servidor. ¿Cuál de los dos tiene los permisos sobre la carpeta?**
   El `juan` creado en el cliente (`W11-CLI`) sirve únicamente para que la persona pueda iniciar sesión e identificarse delante de su propio ordenador. El `juan` creado en el servidor (`W11-SRV`) es el que valida el acceso por red y sobre el que recaen los permisos NTFS y de recurso compartido de `C:\Compartida` (por eso los archivos creados aparecen con propietario `W11-SRV\juan`).
3. **Explica la diferencia entre permisos del recurso compartido y permisos NTFS. Inventa un ejemplo en el que una deje pasar y la otra no.**
   Los permisos del recurso compartido regulan el acceso únicamente cuando alguien entra a través de la red por SMB, mientras que los permisos NTFS se aplican directamente en el sistema de archivos del disco tanto si accedes por red como si estás sentado físicamente frente al servidor; ante conflicto, siempre prevalece el más restrictivo. **Ejemplo:** Si en el recurso compartido damos `Control total` a `Todos`, pero en los permisos NTFS de `C:\Compartida` solo concedemos permiso de `Lectura` a `pedro`, la primera cerradura le dejará entrar por red, pero la segunda cerradura (NTFS) le bloqueará cuando intente crear o borrar un archivo.
4. **`maria` ha borrado un archivo de `juan`, y `ana` uno de `pedro`. Pon un ejemplo real de oficina en el que esto sea un problema serio. ¿Qué cambiarías?**
   En una gestoría, un empleado de administración podría borrar por error la carpeta de nóminas o las declaraciones trimestrales de impuestos preparadas por el departamento contable, y como los archivos eliminados en una unidad de red no van a la Papelera de reciclaje, la pérdida sería inmediata. Para evitarlo cambiaría el esquema de permisos: en lugar de dar permiso `Modificar` global a todos los usuarios autentificados, crearía subcarpetas por departamento o usuario asignando permisos NTFS específicos (lectura para unos y escritura/borrado solo para los responsables de cada área, tal como se hace en `B1.16c`).
5. **En la empresa de tu tío hay 15 ordenadores en grupo de trabajo y 15 empleados. Una empleada cambia su contraseña. ¿Qué hay que hacer para que siga entrando en la carpeta compartida? ¿Qué te sugiere eso?**
   Habría que ir manualmente ordenador por ordenador (en los 15 equipos del grupo de trabajo, incluido el que hace de servidor) y actualizarle la contraseña a su cuenta local en cada máquina para que vuelvan a coincidir. Esto demuestra que los grupos de trabajo no escalan cuando crece la empresa y que resulta imprescindible implantar un **Directorio Activo (dominio)** para centralizar todos los usuarios y contraseñas en un único servidor.
6. **¿Por qué un tutorial que comparte la carpeta con la cuenta de invitado no funciona en Windows 11 actual? Explícalo sin copiar el Fundamento.**
   Porque por seguridad contra ataques de suplantación en red, las versiones actuales de Windows 11 obligan a que todas las comunicaciones SMB vayan firmadas criptográficamente con las credenciales de un usuario real. Como la cuenta de invitado carece de contraseña válida con la que firmar la sesión, Windows 11 bloquea automáticamente cualquier intento de acceso anónimo o sin contraseña.

🔗 **Enlaces**
- Vídeo de esta fase: https://youtu.be/R-A2u-vkDDA?si=vHW-fdJ-sTz1p6Qj
- Playlist: B1_Entorno 

💭 **Dudas / a repasar**
- Ninguna duda; instantánea `Compartida OK` guardada y lista para configurar permisos granulares por usuario en 