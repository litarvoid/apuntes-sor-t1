- Alumno: Youcef Kaid
- Bloque: B1 — Entorno
- Fase / ejercicio: B1.16a Básico (Opción A · VirtualBox) — Red básica entre dos Windows 11 (Cole / Casa)
- Fecha de inicio: 03/12/2026
- Fecha de entrega: 03/12/2026

🎯 **Qué se pedía**
Crear una Red NAT aislada con salida a Internet (`B1_LAB`, `192.168.100.0/24`) en VirtualBox, importar dos máquinas virtuales Windows 11 Pro ya preparadas (`B1-W11-SRV` y `B1-W11-CLI`) generando nuevas direcciones MAC, comprobar que cada una tiene su propio SID, configurar el perfil de red privado con regla de firewall para ICMPv4 (`ping` bidireccional) y asignar una IP fija al servidor (`192.168.100.10`) manteniendo su conexión a Internet.

### Tabla de configuración de red (Datos reales de mis VM)

| Dato | `b1-w11-srv` (Servidor) | `b1-w11-cli` (Cliente) |
| :--- | :--- | :--- |
| **SID del equipo** | `3826842876-2079159875-1676358676` *(completo: `S-1-5-21-3826842876-2079159875-1676358676-1001`)* | `4230143335-511796793-779802773` *(completo: `S-1-5-21-4230143335-511796793-779802773-1001`)* |
| **Dirección IP (DHCP inicial)** | `192.168.100.3` *(tras Paso 8 fija: `192.168.100.10`)* | `192.168.100.4` |
| **Máscara** | `255.255.255.0` | `255.255.255.0` |
| **Puerta de enlace** | `192.168.100.1` | `192.168.100.1` |
| **Servidor DNS** | `10.239.3.7` / `10.239.3.8` | `10.239.3.7` / `10.239.3.8` |
| **Servidor DHCP** | `192.168.100.2` *(en Paso 8 desaparece al fijar IP)* | `192.168.100.2` |
| **Dirección física (MAC)** | `08-00-27-D9-5F-30` | `08-00-27-A9-AE-3C` |

⌨️ **Comandos y pasos importantes**
- `hostname` — Comprueba el nombre interno del equipo en red (`b1-w11-srv` y `b1-w11-cli`).
- `whoami /user` — Muestra el identificador de seguridad (SID) de la cuenta y del equipo para verificar que ambas máquinas tienen distinto DNI interno.
- `ncpa.cpl` / `ipconfig /all` — Abre las propiedades de red o muestra por consola la IP, máscara, puerta de enlace, DNS, DHCP y dirección MAC.
- `Get-NetRoute -DestinationPrefix 0.0.0.0/0` — Consulta la tabla de rutas para comprobar que el siguiente salto (*NextHop*) hacia Internet es la puerta de enlace (`192.168.100.1`).
- `nslookup www.google.es` — Verifica que el servidor DNS configurado (`10.239.3.7`) resuelve nombres de dominio a direcciones IP.
- `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private` — Cambia el perfil de red de Pública a Privada (también hecho desde *Configuración → Red e Internet*).
- `wf.msc` / `New-NetFirewallRule` — Crea una regla de entrada en el firewall de Windows que permite únicamente solicitudes de eco ICMPv4 (*ping*) en el perfil **Privado**.
- `ping <IP>` — Comprueba la conectividad bidireccional entre cliente (`192.168.100.4`) y servidor (`192.168.100.10`) con 0% de paquetes perdidos y verifica antes del Paso 8 que `192.168.100.10` está libre.
- `arp -a` — Muestra la tabla ARP local que relaciona las direcciones IP de los vecinos de red con sus direcciones MAC físicas.

🛠️ **Qué he hecho**
1. Comprobé el tamaño de los archivos `B1-W11-SRV.ova` y `B1-W11-CLI.ova` en la carpeta `Limpio` para asegurar que estaban íntegros, arranqué OBS y me presenté mostrando mi identidad.
2. En VirtualBox (*Administrador de red → Redes NAT*), creé antes de importar la red `B1_LAB` con prefijo IPv4 `192.168.100.0/24` y DHCP activado.
3. Importé `B1-W11-SRV.ova` y `B1-W11-CLI.ova` de uno en uno marcando obligatoriamente la opción **«Generar nuevas direcciones MAC para todos los adaptadores de red»**.
4. Configuré el *Adaptador 1* de ambas VM conectado a **Red NAT** (`B1_LAB`) con el cable conectado, apunté sus MAC (`08-00-27-D9-5F-30` y `08-00-27-A9-AE-3C`) y tomé con las máquinas apagadas las instantáneas `B1.16a Cole 00 Importadas` *(o `Casa` según corresponda)*.
5. Inicié sesión en ambas con el usuario `b1-w11-srv`, comprobé sus nombres de equipo (`b1-w11-srv` y `b1-w11-cli`), sus SID distintos (`whoami /user`) y anoté todos sus parámetros de red mediante `ipconfig /all`.
6. Verifiqué la ruta por defecto (`Get-NetRoute`) y la resolución de nombres (`nslookup www.google.es`) desde `b1-w11-cli`.
7. Cambié el perfil de red a **Red privada** en ambas máquinas, creé en el firewall (`wf.msc`) la regla de entrada `LAB Ping entrante (ICMPv4)` solo para perfil privado, comprobé el `ping` en ambos sentidos con 0% de pérdida y revisé la tabla `arp -a`.
8. Comprobé que `192.168.100.10` estaba libre y configuré esa IP fija en `b1-w11-srv` con máscara `255.255.255.0`, puerta de enlace `192.168.100.1` y los servidores DNS de mi tabla (`10.239.3.7` y `10.239.3.8`).
9. Reinicié `b1-w11-srv` para confirmar que mantenía la IP fija (`DHCP habilitado: No`), que seguía haciendo `ping` en ambos sentidos y que tenía acceso a Internet (`nslookup`), apagué ambas VM y creé las instantáneas finales `B1.16a Cole Red OK` *(o `Casa`)*.

🚩 **Qué me ha fallado y cómo lo he resuelto**
- Nada. *(Si te salió algún error real durante la grabación, cámbialo por el fallo exacto y cómo lo solucionaste).*

🤔 **Respuestas a las preguntas**
1. **Explica con tus palabras qué hace cada uno de los cinco datos de tu tabla. Para cada uno, di qué fallaría si estuviera mal.**
   - **Dirección IP:** Es el identificador único de cada máquina dentro de la red (`192.168.100.3` / `.10` en el servidor y `192.168.100.4` en el cliente). Si está mal o duplicada, hay conflicto de direcciones y el equipo no puede enviar ni recibir paquetes correctamente.
   - **Máscara de subred:** Define qué parte de la IP identifica a la red y qué parte al equipo (`255.255.255.0`), indicando quiénes son vecinos directos. Si es incorrecta, la máquina creerá que su vecino está fuera de su red e intentará enviarle los paquetes a través de la puerta de enlace en lugar de directamente.
   - **Puerta de enlace:** Es la dirección del router (`192.168.100.1`) al que se envían todos los paquetes que van fuera de la red local. Si falta o es errónea, los equipos se ven entre ellos en local pero se quedan sin salida a Internet.
   - **Servidor DNS:** Traduce nombres de dominio legibles (como `www.google.es`) a sus direcciones IP numéricas (`10.239.3.7` y `10.239.3.8`). Si falla, habrá conexión por IP pero no se podrá navegar escribiendo nombres web.
   - **Servidor DHCP:** Es el servicio integrado en la Red NAT (`192.168.100.2`) que asigna automáticamente IP, máscara, puerta de enlace y DNS al arrancar. Si falla o no existe, los clientes no reciben configuración automática y quedan incomunicados salvo que se configuren a mano.
2. **Antes de dar IP fija al servidor, la ventana Detalles mostraba un «Servidor DHCP». Después ya no. ¿Por qué?**
   Porque al configurar la IP `192.168.100.10` de forma estática (manual) y desactivar el DHCP en esa interfaz, ningún servidor DHCP (`192.168.100.2`) ha asignado ni renovado esa dirección; por tanto, ya no existe ningún servidor concesionario asociado a la tarjeta de red.
3. **Imagina que en el Paso 8 hubieras dejado la puerta de enlace en blanco. ¿El servidor seguiría haciendo ping al cliente? ¿Y nslookup www.google.es? Explica por qué una cosa sí y la otra no.**
   **Sí** podría hacer `ping` al cliente (`192.168.100.4`), porque ambos comparten la misma subred (`192.168.100.0/24`) y se comunican directamente por capa 2 mediante sus direcciones MAC sin necesitar un router. En cambio, **`nslookup www.google.es` fallaría**, porque tanto los servidores DNS (`10.239.3.7` / `.8`) como Internet están fuera de su subred y, sin puerta de enlace (`192.168.100.1`), el servidor no sabe a quién entregar los paquetes que salen de su red local.
4. **¿Qué habría pasado si hubieras importado conservando las MAC, y tu compañero de al lado también? Usa la palabra DHCP en tu respuesta.**
   Ambos tendríamos máquinas virtuales con exactamente las mismas direcciones MAC físicas. Si compartiéramos segmento de red, el servidor **DHCP** identificaría las tarjetas como si fueran el mismo dispositivo y les asignaría la misma dirección IP, provocando conflictos de IP, cortes intermitentes de conexión y paquetes perdidos.
5. **Tu regla de ping es solo para el perfil privado. Pon un ejemplo tuyo de situación real en la que eso te protege.**
   Si me llevo el portátil a una cafetería o al tren y me conecto a su Wi-Fi abierta, Windows la clasifica como **Red pública**. Al estar mi regla restringida únicamente al perfil **Privado**, el firewall sigue bloqueando las peticiones ICMP entrantes y evita que otros usuarios conectados a esa misma red pública puedan escanear o detectar mi equipo mediante `ping`.
6. **En `arp -a` aparecía la MAC del servidor, pero no la de Google, aunque hiciste `nslookup` a Google. ¿Por qué?**
   Porque el protocolo ARP solo resuelve direcciones MAC de equipos que están dentro de la misma red local (vecinos directos, como `08-00-27-D9-5F-30`). Para comunicarse con Google, que está en Internet fuera de nuestra subred, el equipo envía el paquete a la puerta de enlace (`192.168.100.1`), por lo que en la tabla ARP aparece la MAC del router virtual y nunca la de servidores externos.
7. **Explica qué es el SID con un ejemplo tuyo, distinto del DNI. ¿Qué hizo el profesor con la base, antes de clonarla, para que tus dos máquinas tengan SID distintos?**
   El SID es como el **número de bastidor (VIN) de un coche**: aunque salgan dos coches idénticos de fábrica en color y motor, cada uno lleva grabado un número único de chasis para identificarlo legalmente. Antes de clonar la máquina base, el profesor ejecutó **Sysprep (opción Generalizar)** para borrar el SID original, de forma que al arrancar por primera vez cada clon (`b1-w11-srv` y `b1-w11-cli`) generara su propio identificador único.
8. **¿Por qué no se puede importar dos veces el mismo OVA, ni clonar una de las máquinas importadas? ¿Qué verías en esta práctica y qué fallaría en B1.16b? Usa la idea del impreso en blanco y del DNI rellenado.**
   Los OVA entregados ya no son una base sellada (un impreso en blanco), sino máquinas que ya arrancaron y tienen su **DNI rellenado** (su propio SID interno). Si importas dos veces el mismo OVA o clonas una VM ya importada, obtienes dos equipos gemelos con exactamente el mismo SID. En esta práctica (`B1.16a`) aparentemente todo funcionaría y el `ping` respondería, pero en `B1.16b` Windows 11 rechazaría la autenticación entre equipos con el mismo SID mostrando un error falso de contraseña incorrecta al intentar acceder a carpetas compartidas.
9. **La Red NAT `B1_LAB` no venía dentro de los OVA. ¿Por qué? ¿Por qué hay que crearla antes de importar?**
   Porque un archivo OVA empaqueta únicamente la configuración hardware y el disco duro de la máquina virtual, mientras que la Red NAT es una infraestructura externa propia de la configuración global de VirtualBox (igual que el router de casa no viene dentro de la caja de un portátil nuevo). Hay que crearla antes de importar para que, al traer las VM, exista ya la red `B1_LAB` donde conectar sus tarjetas virtuales.



### Tabla de configuración de red (Datos reales de mis VM)

| Dato | `b1-w11-srv` (Servidor) | `b1-w11-cli` (Cliente) |
| :--- | :--- | :--- |
| **SID del equipo** | `3826842876-2079159875-1676358676` *(completo: `S-1-5-21-3826842876-2079159875-1676358676-1001`)* | `4230143335-511796793-779802773` *(completo: `S-1-5-21-4230143335-511796793-779802773-1001`)* |
| **Dirección IP (DHCP inicial)** | `192.168.100.3` *(tras Paso 8 fija: `192.168.100.10`)* | `192.168.100.4` |
| **Máscara** | `255.255.255.0` | `255.255.255.0` |
| **Puerta de enlace** | `192.168.100.1` | `192.168.100.1` |
| **Servidor DNS** | `10.239.3.7` / `10.239.3.8` | `10.239.3.7` / `10.239.3.8` |
| **Servidor DHCP** | `192.168.100.2` *(en Paso 8 desaparece al fijar IP)* | `192.168.100.2` |
| **Dirección física (MAC)** | `08-00-27-D9-5F-30` | `08-00-27-A9-AE-3C` |

⌨️ **Comandos y pasos importantes**
- `hostname` — Comprueba el nombre interno del equipo en red (`b1-w11-srv` y `b1-w11-cli`).
- `whoami /user` — Muestra el identificador de seguridad (SID) de la cuenta y del equipo para verificar que ambas máquinas tienen distinto DNI interno.
- `ncpa.cpl` / `ipconfig /all` — Abre las propiedades de red o muestra por consola la IP, máscara, puerta de enlace, DNS, DHCP y dirección MAC.
- `Get-NetRoute -DestinationPrefix 0.0.0.0/0` — Consulta la tabla de rutas para comprobar que el siguiente salto (*NextHop*) hacia Internet es la puerta de enlace (`192.168.100.1`).
- `nslookup www.google.es` — Verifica que el servidor DNS configurado (`10.239.3.7`) resuelve nombres de dominio a direcciones IP.
- `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private` — Cambia el perfil de red de Pública a Privada (también hecho desde *Configuración → Red e Internet*).
- `wf.msc` / `New-NetFirewallRule` — Crea una regla de entrada en el firewall de Windows que permite únicamente solicitudes de eco ICMPv4 (*ping*) en el perfil **Privado**.
- `ping <IP>` — Comprueba la conectividad bidireccional entre cliente (`192.168.100.4`) y servidor (`192.168.100.10`) con 0% de paquetes perdidos y verifica antes del Paso 8 que `192.168.100.10` está libre.
- `arp -a` — Muestra la tabla ARP local que relaciona las direcciones IP de los vecinos de red con sus direcciones MAC físicas.

🛠️ **Qué he hecho**
1. Comprobé el tamaño de los archivos `B1-W11-SRV.ova` y `B1-W11-CLI.ova` en la carpeta `Limpio` para asegurar que estaban íntegros, arranqué OBS y me presenté mostrando mi identidad.
2. En VirtualBox (*Administrador de red → Redes NAT*), creé antes de importar la red `B1_LAB` con prefijo IPv4 `192.168.100.0/24` y DHCP activado.
3. Importé `B1-W11-SRV.ova` y `B1-W11-CLI.ova` de uno en uno marcando obligatoriamente la opción **«Generar nuevas direcciones MAC para todos los adaptadores de red»**.
4. Configuré el *Adaptador 1* de ambas VM conectado a **Red NAT** (`B1_LAB`) con el cable conectado, apunté sus MAC (`08-00-27-D9-5F-30` y `08-00-27-A9-AE-3C`) y tomé con las máquinas apagadas las instantáneas `B1.16a Cole 00 Importadas` *(o `Casa` según corresponda)*.
5. Inicié sesión en ambas con el usuario `b1-w11-srv`, comprobé sus nombres de equipo (`b1-w11-srv` y `b1-w11-cli`), sus SID distintos (`whoami /user`) y anoté todos sus parámetros de red mediante `ipconfig /all`.
6. Verifiqué la ruta por defecto (`Get-NetRoute`) y la resolución de nombres (`nslookup www.google.es`) desde `b1-w11-cli`.
7. Cambié el perfil de red a **Red privada** en ambas máquinas, creé en el firewall (`wf.msc`) la regla de entrada `LAB Ping entrante (ICMPv4)` solo para perfil privado, comprobé el `ping` en ambos sentidos con 0% de pérdida y revisé la tabla `arp -a`.
8. Comprobé que `192.168.100.10` estaba libre y configuré esa IP fija en `b1-

🔗 **Enlaces**
- Vídeo de esta fase: https://youtu.be/AOq68qSe9gc?si=oDvP9PX2BBX7xEHH
- Playlist: B1_Entorno

💭 **Dudas / a repasar**
- Ninguna duda; entorno base listo con sus instantáneas `Red OK` para continuar 
