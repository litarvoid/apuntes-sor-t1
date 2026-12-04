- Alumno: Youcef Kaid
- Bloque: B1 — Entorno
- Fase / ejercicio: B1.16a Avanzado (Cole)
- Fecha de inicio: 04/12/2026
- Fecha de entrega: (rellenar según la tarea de Teams)

🎯 Qué se pedía
Montar dos máquinas virtuales con Windows 11 Pro en VirtualBox a partir de una máquina base sellada con Sysprep, conectarlas a la Red NAT B1_LAB (192.168.100.0/24), comprobar identidad/red/DNS/ping y configurar una IP estática en el servidor (192.168.100.10) comprobando que se mantiene y hay conectividad en ambos sentidos.

⌨️ Comandos y pasos importantes
- `whoami /user` — muestra el usuario actual y su SID completo (los tres bloques numéricos centrales corresponden al SID del equipo).
- `ipconfig /all` — muestra la configuración de red completa (IP, máscara, puerta de enlace, servidores DNS, DHCP habilitado y dirección física MAC).
- `Get-NetRoute -DestinationPrefix 0.0.0.0/0` — muestra la ruta por defecto y el `NextHop` (puerta de enlace).
- `nslookup www.google.es` — consulta al servidor DNS para resolver el nombre de dominio a una dirección IP.
- `ping <IP>` — comprueba conectividad básica mediante paquetes ICMP entre equipos o hacia la red/Internet.
- `arp -a` — muestra la tabla ARP con la relación entre direcciones IP y direcciones MAC conocidas en la red.
- `Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled` — desactiva DHCP en el adaptador Ethernet.
- `Remove-NetIPAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4 -Confirm:$false` — elimina la dirección IPv4 anterior del adaptador.
- `New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.100.10 -PrefixLength 24` — asigna la dirección IP estática con prefijo `/24` (`255.255.255.0`).
- `New-NetRoute -InterfaceAlias "Ethernet" -DestinationPrefix "0.0.0.0/0" -NextHop 192.168.100.1` — configura la puerta de enlace predeterminada (`192.168.100.1`).
- `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses @("1.1.1.1","8.8.8.8")` — establece los servidores DNS principal (`1.1.1.1`) y secundario (`8.8.8.8`).

| Dato                   | W11-SRV                                      | W11-CLI                                       |     |
| :--------------------- | :------------------------------------------- | :-------------------------------------------- | --- |
| SID del equipo         | (completar con el SID de W11-SRV)            | (completar con el SID de W11-CLI)             |     |
| Dirección IP           | `192.168.100.10`                             | 192.168.100.20                                |     |
| Máscara                | `255.255.255.0`                              | `255.255.255.0`                               |     |
| Puerta de enlace       | `192.168.100.1`                              | `192.168.100.1`                               |     |
| Servidor DNS           | `1.1.1.1`, `8.8.8.8`                         | `1.1.1.1`, `8.8.8.8`                          |     |
| Servidor DHCP          | No aplica (IP estática; DHCP habilitado: no) | `No aplica (IP estática; DHCP habilitado: no) |     |
| Dirección física (MAC) | `08-00-27-F2-2F-E4`                          | 08-00-27-91-1A-B9                             |     |

![W11-SRV](Pasted%20image%2020261204122355.png)


![W11-CLI](Pasted%20image%2020261204122415.png)











🛠️ Qué he hecho
He trabajado sobre la máquina del servidor (`B1-W11-SRV`, con nombre de equipo `W11-SRV` y usuario `b1w11srv`) dentro de VirtualBox en la Red NAT `B1_LAB` (`192.168.100.0/24`). Revisé la configuración inicial con `ipconfig /all`, desactivé DHCP en la interfaz `Ethernet`, eliminé la configuración IP anterior, asigné la IP estática `192.168.100.10/24` y la ruta por defecto hacia `192.168.100.1`, configuré los servidores DNS `1.1.1.1` y `8.8.8.8`, comprobé la resolución con `nslookup` y verifiqué los `ping` antes de preparar las instantáneas finales (`B1.16a Cole Red OK`).

🚩 Qué me ha fallado y cómo lo he resuelto
- `Set-DnsClientServerAddress : No se encuentra ningún parámetro que coincida con el nombre del parámetro 'InterfaceAlicas'.` — Había escrito `InterfaceAlicas` en lugar de `InterfaceAlias` y faltaba un espacio antes de `@("1.1.1.1","8.8.8.8")`; lo corregí escribiendo `-InterfaceAlias "Ethernet" -ServerAddresses @("1.1.1.1","8.8.8.8")`.
- `Set-DnsClientServerAddress : El cliente no tenía acceso disponible a un recurso CIM.` (`PermissionDenied`) — La consola de PowerShell no estaba ejecutada como administrador; abrí PowerShell/Terminal como administrador para tener permisos sobre la configuración de red.
- `Remove-NetIPAddress : No se encuentra ningún parámetro que coincida con el nombre del parámetro 'InterfaceAlicas'.` — Mismo error tipográfico en el nombre del parámetro; lo corregí usando `-InterfaceAlias`.
- `Remove-NetIPRoute : El término 'Remove-NetIPRoute' no se reconoce como nombre de un cmdlet...` — El cmdlet correcto para rutas es `Remove-NetRoute` (y al quitar la IP anterior ya no hacía falta forzar ese comando).
- `Get-NetIPAddress : No se encuentra ningún parámetro que coincida con el nombre del parámetro 'AddressesFamily'.` — Había puesto una `s` de más en `AddressesFamily`; lo corregí a `-AddressFamily`.
- `New-NetIPAddress : No se encuentra ningún parámetro que coincida con el nombre del parámetro 'DefaultGateway'.` — Asigné primero la IP con `New-NetIPAddress` y añadí la puerta de enlace (`192.168.100.1`) mediante `New-NetRoute -InterfaceAlias "Ethernet" -DestinationPrefix "0.0.0.0/0" -NextHop 192.168.100.1`.
- `Set-DnsClientAddress : El término 'Set-DnsClientAddress' no se reconoce como nombre de un cmdlet...` — Faltaba la palabra `Server` en el cmdlet; lo corregí a `Set-DnsClientServerAddress`.

🤔 Respuestas a las preguntas
1. (Responde con tus palabras qué hace cada uno de los cinco datos de tu tabla —IP, máscara, puerta de enlace, DNS y DHCP— y qué fallaría si estuviera mal.)
2. (Explica por qué antes de poner IP fija aparecía «Servidor DHCP» y después de ponerla fija ya no.)
3. (Explica si con la puerta de enlace en blanco funcionaría el `ping` al cliente y `nslookup www.google.es`, y por qué.)
4. (Explica qué habría ocurrido al clonar conservando las MAC, usando la palabra DHCP.)
5. (Pon un ejemplo real tuyo en el que limitar la regla de ping solo al perfil privado te proteja.)
6. (Explica por qué en `arp -a` salía la MAC del servidor pero no la de Google tras hacer `nslookup` a Google.)
7. (Explica por qué cambiar MAC y nombre no basta sin `Generalizar` / SID distinto, pon un ejemplo propio del SID distinto del DNI y explica qué hace `Generalizar`.)
8. (Explica por qué la base se sella recién instalada, sin cable y sin usuarios, y no después de usarla.)

🔗 Enlaces
- Vídeo de esta fase: https://youtu.be/9TccCMVdn7o?si=fn2AT7IZrpfnmXFy
- Playlist: B1_Entorno

💭 Dudas / a repasar
- Repasar bien la diferencia entre `New-NetIPAddress` y `New-NetRoute` para poner la puerta de enlace por comandos, y completar las instantáneas finales `B1.16a Cole Red OK` tras el reinicio y la verificación final.
