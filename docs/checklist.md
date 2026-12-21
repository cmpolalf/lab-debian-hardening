# Checklist de administración y endurecimiento

## Situación registrada el 11/12/2026

| Prueba | Criterio observable | Estado histórico |
|---|---|---|
| Actualización | Registro de APT y kernel tras el reinicio | Documentada |
| SSH por clave | Sesión autorizada y configuración efectiva | Documentado |
| Escucha local | Resultado revisado de `nmap -sV localhost` | Documentado |
| Cortafuegos | Estado y políticas de UFW tras el reinicio | Documentado |
| Servicios | Estado de ocho servicios y disponibilidad posterior | Documentado |
| Pi-hole | Actualización del componente principal y FTL | Documentada |
| Monitorización | Cinco monitores de Uptime Kuma en verde | Documentado |
| Lynis | 272 pruebas, 0 avisos, índice y sugerencias | Documentado |
| Limpieza de paquetes | Kernel residual purgado | Documentada |
| Contabilidad de procesos | Instalación de acct y sysstat | Documentada |
| Aviso de acceso | Archivo de aviso configurado y reevaluación Lynis | Aplicado; reevaluación pendiente |
| Copia y restauración | Restauración comprobada en una VM distinta | Pendiente |
| DNS de un cliente | Consultas correctas a través de Pi-hole | Pendiente de nueva comprobación |
| Red administrativa | Acceso solo desde orígenes permitidos, incluyendo IPv6 si aplica | Pendiente de comprobación completa |
| Helpdesk | Tickets, categorías, roles y restauración GLPI | Pendiente |

Los estados reflejan la documentación histórica. El estado actual del servidor no se ha consultado durante la preparación del repositorio.

## Plantilla para la siguiente sesión autorizada

- [ ] Identificar alcance, permisos y copia de recuperación.
- [ ] Registrar versión e inventario antes de modificar.
- [ ] Comprobar políticas y acceso desde cliente autorizado.
- [ ] Comprobar individualmente cada servicio.
- [ ] Probar DNS desde un cliente y guardar únicamente el resultado anonimizado.
- [ ] Comprobar apertura de puertos desde los segmentos de prueba previstos.
- [ ] Probar reinicio y recuperación; registrar servicios y monitores.
- [ ] Realizar restauración de una copia en una VM separada.
- [ ] Ejecutar Lynis con versión y alcance registrados.
- [ ] Documentar decisiones, comprobar funcionamiento y repetir Lynis.
- [ ] Revisar evidencia antes de compartir.

## Registro de una comprobación

| Fecha UTC | Comando o acción | Resultado esperado | Observado | Estado | Evidencia saneada |
|---|---|---|---|---|---|
| AAAA-MM-DD | Pendiente | Pendiente | Sin ejecutar | Pendiente | Referencia local de ejemplo |

La fila es una plantilla vacía para completar con resultados reales.