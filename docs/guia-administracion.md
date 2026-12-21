# Guía de administración y verificación de Debian 13

Esta guía recoge procedimientos reproducibles basados en la documentación histórica del laboratorio y en la documentación técnica oficial. Las secuencias propuestas se revisaron documentalmente para preparar el portfolio, y su ejecución en una VM nueva está pendiente.

## 1. Preparar una máquina de laboratorio

Instala Debian 13 en un equipo propio o una VM con consola disponible. Mantén una copia o instantánea antes de aplicar cambios. Comprueba los recursos y la versión desde la consola.

```bash
cat /etc/os-release
uname -r
df -h
free -h
ip -brief address
```

Los resultados sirven para inventariar el sistema. Las direcciones e identificadores de la red pertenecen a los registros privados de la práctica.

## 2. Mantenimiento e inventario

Antes de actualizar, comprueba los servicios actuales y revisa el plan de cambios de APT. Los cambios se aplican en una ventana de mantenimiento con una forma de recuperar la consola.

```bash
systemctl --failed --no-pager
apt list --upgradable
sudo apt update
apt list --upgradable
sudo apt upgrade
```

Revisa si el sistema necesita reinicio. Guarda el estado inicial y vuelve a comprobar kernel, servicios, puertos y acceso tras un reinicio programado. La revisión de Debian trixie y sus actualizaciones de seguridad se publica en la documentación oficial. [Información de Debian 13](https://www.debian.org/releases/trixie/).

## 3. Administración remota mediante OpenSSH

En una VM nueva, instala OpenSSH si falta y habilita el servicio.

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh.service
systemctl is-active ssh.service
sudo sshd -t
```

En un cliente de laboratorio, genera una clave propia y utiliza el mecanismo de copia de clave pública con una cuenta autorizada. Mantén la clave privada y su frase de protección en el cliente.

```bash
ssh-keygen -t ed25519
ssh-copy-id operador@lab-server01
ssh operador@lab-server01
```

Los nombres `operador` y `lab-server01` son ejemplos. Para que funcionen, prepara previamente la cuenta y la resolución de nombre de la VM. Si utilizas un cliente Windows sin `ssh-copy-id`, sigue el procedimiento de instalación de la clave pública correspondiente a tu cliente.

Revisa la configuración efectiva del servidor SSH antes de tocarla. Una opción de política debe probarse con la cuenta y origen correspondientes si existen bloques `Match`.

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication) '
```

En un entorno de prueba, el objetivo es permitir el acceso por clave, limitar cuentas administrativas y revisar el acceso de root. Comprueba desde una segunda sesión que el acceso por clave funciona antes de cambiar el método de autenticación. Conserva una consola y sesión abierta durante cualquier modificación. [Manual de sshd para Debian](https://manpages.debian.org/trixie/openssh-server/sshd.8.en.html).

## 4. Cortafuegos y servicios expuestos

Inventaría las escuchas y compara cada una con la función prevista del servidor.

```bash
sudo ss -lntup
sudo ufw status verbose
sudo ufw status numbered
sudo fail2ban-client status
```

En el laboratorio los servicios se limitan a clientes autorizados. La sintaxis de una regla se puede revisar sin aplicarla mediante `--dry-run`. Este ejemplo usa direcciones reservadas para documentación; sustitúyelas por la subred privada de una VM propia antes de realizar una prueba de conectividad.

```bash
sudo ufw --dry-run allow in proto tcp from 192.0.2.0/24 to any port 22
sudo ufw --dry-run allow in proto tcp from 192.0.2.0/24 to any port 9090
```

Los ejemplos muestran la estructura de reglas de acceso restricto. Para desplegarlas, valida el origen de administración, revisa el estado del cortafuegos, comprueba IPv4 e IPv6 y mantén una consola de recuperación. Si utilizas Tailscale, comprueba también sus políticas de acceso. [Manual de UFW](https://manpages.debian.org/trixie/ufw/ufw.8.en.html) · [Control de acceso de Tailscale](https://tailscale.com/docs/reference/grants-vs-acls).

Para inventariar puertos TCP accesibles localmente, puedes ejecutar Nmap contra el propio equipo de laboratorio.

```bash
nmap -sV localhost
```

Una prueba desde localhost solo describe lo que responde desde ese origen. La comprobación de accesibilidad debe repetirse desde un cliente autorizado y, si el diseño lo requiere, desde un segmento de prueba con acceso restringido.

## 5. Cockpit

En una VM nueva, instala Cockpit y activa el socket de systemd.

```bash
sudo apt install cockpit
sudo systemctl enable --now cockpit.socket
systemctl status cockpit.socket --no-pager
```

En el navegador de un cliente autorizado, accede mediante HTTPS al servidor de prueba y revisa los servicios. El puerto habitual de Cockpit es 9090. Verifica la confianza del certificado y limita su alcance a la red administrativa. [Guía de arranque de Cockpit](https://cockpit-project.org/guide/latest/startup.html).

## 6. Pi-hole, DNS y acceso privado

Sigue la documentación de instalación de Pi-hole en una VM compatible. Revisa la versión, el estado del filtrado y la resolución DNS sin exportar los dominios consultados por usuarios.

```bash
pihole version
pihole status
dig @127.0.0.1 example.org A
```

La consulta local presupone que el DNS escucha en localhost y que `dig` está disponible (paquete `dnsutils`). Desde un cliente de laboratorio, usa la IP real asignada a esa VM solo dentro de la red de pruebas y comprueba la resolución y el funcionamiento del filtrado.

Para cambiar el DNS distribuido por DHCP, primero prueba un único cliente y prepara la restauración del DNS anterior. Reserva una dirección para evitar que el servidor cambie por DHCP. La nota histórica dejó pendientes la reserva y configuración de DNS del router.

Tailscale permite la administración desde clientes específicos según la política configurada. Revisa conectividad y estado mediante `tailscale status` en la consola autorizada. Sus salidas pueden mostrar usuarios, nombres de red y direcciones, por lo que la evidencia publicable debe contener únicamente conclusiones generalizadas.

[Comandos de Pi-hole](https://docs.pi-hole.net/core/pihole-command/) · [CLI de Tailscale](https://tailscale.com/docs/reference/tailscale-cli).

## 7. Monitorización y recuperación

Identifica los nombres de unidad reales antes de comprobarlos; algunos servicios pueden iniciarse por socket o por un gestor de procesos distinto de systemd.

```bash
systemctl list-unit-files --type=service --type=socket
systemctl is-active ssh.service
systemctl is-active cockpit.socket
systemctl --failed --no-pager
sudo journalctl -u ssh.service -b --no-pager -n 40
```

Comprueba las unidades individualmente para distinguir cada resultado. Si Uptime Kuma está gestionado por PM2, ejecuta `pm2 status` como el usuario autorizado que administra esa instancia y revisa los monitores. Verifica respuestas de cada servicio desde el cliente de prueba. Documenta el resultado antes y después del reinicio con fecha y alcance.

Prepara una copia de configuración y los datos de las aplicaciones en almacenamiento privado y prueba una restauración en otra VM. La restauración es una comprobación pendiente en el registro histórico.

[Manual de systemctl](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html).

## 8. Auditoría con Lynis

Instala Lynis desde el repositorio de Debian en una máquina de laboratorio.

```bash
sudo apt install lynis
lynis --version
sudo lynis audit system
```

Registra fecha, sistema, versión de Lynis, número de pruebas, avisos, sugerencias e índice. Revisa las explicaciones de los hallazgos antes de decidir una modificación. Los registros detallados permanecen privados.

Prioriza cambios de acuerdo con su impacto, reversibilidad y requisitos del servicio. Después de cada modificación, comprueba los servicios y repite la auditoría para comparar bajo un contexto equivalente. Las sugerencias y el índice ayudan a orientar el trabajo; una valoración de seguridad requiere también revisión de configuración y del alcance de las pruebas.

[Documentación de Lynis](https://cisofy.com/documentation/lynis/).

## 9. Cómo entregar evidencias

- Registra fecha, comando, resultado esperado y resultado observado.
- Clasifica cada hallazgo como aplicado, verificado, pendiente o aplazado, con motivo.
- Sanitiza capturas y salidas: direcciones, nombres de red, usuarios, rutas, claves, registros y datos de terceros.
- Usa el [checklist](checklist.md) y el [registro histórico de resultados](../evidencias/resultados-lynis.md) como referencia.