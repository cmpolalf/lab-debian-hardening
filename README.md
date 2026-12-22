# Laboratorio Debian: administración y hardening

Proyecto personal de soporte IT y sistemas. Documentación de un servidor Debian 13 reutilizado para practicar administración Linux, administración remota, DNS, redes y revisión de seguridad.

| Aspecto | Evidencia conservada |
|---|---|
| Sistema | Debian 13, entorno personal de laboratorio |
| Auditoría con Lynis | 272 pruebas y 0 avisos en el registro del 11/12/2026 |
| Índice de hardening | 65 → 68 → 79 en sucesivas revisiones documentadas |
| Revisión del 11/12 | 79 → 79; sugerencias 34 → 31 |
| Recuperación tras reinicio | Ocho servicios activos, UFW conservado y cinco monitores de disponibilidad en verde, según las notas de aquel día |

Los valores son históricos y proceden del resumen conservado del laboratorio. La configuración actual y una nueva ejecución de Lynis están pendientes de contrastar. El índice de hardening orienta la priorización de mejoras; debe interpretarse junto con el contexto, las pruebas y los riesgos pendientes.

## Qué se practicó

| Componente | Trabajo documentado |
|---|---|
| Debian y APT | Mantenimiento del sistema, revisión de paquetes y comprobación después de reiniciar |
| OpenSSH | Administración remota y acceso mediante claves |
| UFW y fail2ban | Revisión de filtrado y protección frente a intentos de acceso |
| Pi-hole | DNS de laboratorio, actualización y estado del servicio |
| Cockpit | Administración de servicios y revisión del servidor |
| Tailscale | Acceso privado desde dispositivos autorizados |
| GLPI 12.0.3 | Instalación sobre Apache, PHP 8.4 y MariaDB 11.8; categorías, roles y tickets de prueba pendientes |
| Uptime Kuma | Comprobación de disponibilidad y arranque tras el reinicio |
| Lynis | Auditoría, evaluación de hallazgos y seguimiento de acciones |

## Diseño del laboratorio

```mermaid
flowchart LR
    A["Cliente autorizado"] -->|LAN de laboratorio| B["Debian 13"]
    C["Cliente remoto autorizado"] -->|Tailscale| B
    B --> D["SSH / Cockpit"]
    B --> E["Pi-hole (DNS)"]
    B --> F["UFW / fail2ban"]
    B --> G["Auditoría Lynis"]
    B --> H["Monitorización"]
```

El esquema representa los componentes descritos en el registro histórico, con conexiones conceptuales. Las direcciones, nombres y reglas detalladas de la red se generalizaron para compartir la documentación.

## Documentación

- [Guía de administración y verificación](docs/guia-administracion.md): preparación, acceso, cortafuegos, DNS, monitorización y mantenimiento.
- [Checklist de verificación](docs/checklist.md): pruebas y criterios observables.
- [Resultados y decisiones de auditoría](evidencias/resultados-lynis.md): datos históricos y estado de las acciones.
- [Informe HTML de Lynis saneado](evidencias/informe-lynis-2026-12-11.html): informe de revisión del 11/12/2026, adaptado para publicación.

## Próximos pasos

- Crear las copias de seguridad y comprobar su restauración.
- Verificar la reserva de dirección y el uso de Pi-hole como DNS desde un cliente de prueba.
- Repetir la auditoría Lynis y contrastar el estado de cada sugerencia.
- Configurar GLPI para practicar helpdesk: categorías, roles y tickets.

El material corresponde a prácticas de aprendizaje personales. Las operaciones de la guía se plantean para máquinas propias o autorizadas y deben ajustarse a cada entorno. Consulta también las comprobaciones y limitaciones de las evidencias.

Licencia [MIT](LICENSE).